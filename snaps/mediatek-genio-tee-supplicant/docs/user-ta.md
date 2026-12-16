# Shipping your own TA with an application snap

This page shows how an application snap brings its own OP-TEE Trusted
Application (TA) to `mediatek-genio-tee-supplicant`, using the example snap in
[examples/optee-hello](examples/optee-hello). Every command and output below
was run with the snap of this tree on a Genio 520 EVK (UFS, Secure Boot) with
Ubuntu Core 24 and OP-TEE OS 3.19. Process IDs and revision numbers differ
between runs.

## How it works

OP-TEE OS does not read TAs from the normal world's filesystem. When a client
opens a session to a TA that OP-TEE OS does not have, it asks the supplicant
(an RPC to `tee-supplicant`), which reads `<uuid>.ta` and hands it over.
OP-TEE OS then checks the signature and loads it.

A strictly confined snap cannot write into another snap's data, so the TA
travels through a **content interface**:

```
 your app snap                          mediatek-genio-tee-supplicant
 ------------------                     -----------------------------
 slot  optee-ta  ---- bind mount --->   plug optee-ta
   $SNAP/optee-ta                         $SNAP/providers/optee-ta
     lib/optee_armtz/<uuid>.ta                     ^
     usr/lib/tee-supplicant/plugins/<uuid>.plugin  |  opened on every request
                                              tee-supplicant
```

tee-supplicant tries `<prefix>/lib/optee_armtz/<uuid>.ta` for a fixed list of
prefixes and opens the file again on every request. In this order:

1. `/var/snap/mediatek-genio-tee-supplicant/common`, for TAs copied by hand;
2. `providers/optee-ta`, `providers/optee-ta-2`, ... up to `-4`;
3. `providers/xtest`, `providers/xtest-2`, ... up to `-4`, for the x-test snap.

The list is a build setting of the snap (`CFG_TEE_CLIENT_LOAD_PATH`) and needs
no change in the supplicant's source. A snap that is connected, refreshed or
disconnected is therefore noticed by the next request, and the supplicant is
not restarted for it.

The mounts exist only in the service's mount namespace, so look at them from
there and not from the host (`ls /snap/mediatek-genio-tee-supplicant/...` on the
host does not show them). Step 4 shows how.

snapd does not restart the service when a plug is connected or disconnected,
or when a provider is refreshed; it only restarts it when the supplicant snap
itself is refreshed (measured with snapd 2.78: 3 connects, 2 disconnects, one
provider refresh, one consumer refresh). Hooks do not fill the gap either: a
`disconnect-plug` hook runs while the slot is still mounted, and nothing runs in
this snap when a provider is refreshed (only the provider's own `post-refresh`
runs, in its own mount namespace). So a TA list kept up to date by hooks goes
stale on exactly the events snapd does not report, and this snap has no hook
for TAs: looking the file up when it is requested has no such gap.

The one exception is supplicant **plugins**: tee-supplicant reads a single
plugin directory, and only when it starts. The service links the plugins of the
connected providers into that directory at start-up, and the connect hook
restarts the service when the connected snap ships a plugin.

The contract between the two snaps:

| What | Value |
|------|-------|
| content interface | `content: optee-ta` on both sides |
| slot (your snap) | `read: [$SNAP/<dir>]` |
| TAs | `<dir>/lib/optee_armtz/<uuid>.ta` (one file per TA, named after the UUID) |
| supplicant plugins (optional) | `<dir>/usr/lib/tee-supplicant/plugins/<uuid>.plugin` |
| plug (this snap) | `optee-ta`, already declared, target `$SNAP/providers/optee-ta` |

## Prerequisites

- A Genio board running Ubuntu Core 24 with OP-TEE OS 3.19 (the supplicant is
  built from optee_client 3.19.0). Check:

  ```
  $ sudo journalctl -k -b | grep "optee: revision"
  Dec 14 14:02:27 genio-520-evk kernel: optee: revision 3.19 (e1468b58)
  ```

  (`dmesg` also works until the kernel log buffer has wrapped.)

- A TA built against the **same OP-TEE release** as the board, and **signed
  with a key the board's OP-TEE OS trusts**. OP-TEE OS refuses everything
  else; the supplicant does no signature check of its own.

  The example uses the development key that ships in optee_os
  (`keys/default_ta.pem`). That works only on boards whose OP-TEE OS was built
  with the default public key, as the board used here was. For a product, sign
  with your own key (`TA_SIGN_KEY=...` when building the TA) and build OP-TEE
  OS with the matching public key.

- An arm64 machine with snapcraft and LXD to build the example (cross-building
  needs more setup).

## Step 1: install the supplicant

```
$ sudo snap install --devmode --dangerous ./mediatek-genio-tee-supplicant_3.19.0_arm64.snap
mediatek-genio-tee-supplicant 3.19.0 installed
$ snap services mediatek-genio-tee-supplicant
Service                                       Startup  Current  Notes
mediatek-genio-tee-supplicant.tee-supplicant  enabled  active   -
$ snap connections mediatek-genio-tee-supplicant
Interface  Plug                                    Slot  Notes
content    mediatek-genio-tee-supplicant:optee-ta  -     -
content    mediatek-genio-tee-supplicant:xtest     -     -
tee        mediatek-genio-tee-supplicant:tee       -     -
$ sudo snap logs mediatek-genio-tee-supplicant
Started snap.mediatek-genio-tee-supplicant.tee-supplicant.service - Service for snap application mediatek-genio-tee-supplicant.tee-supplicant.
tee-supplicant: ufs RPMB backend (--ufs-rpmb-region=1)
Using device /dev/teepriv0.
```

The `optee-ta` plug is not connected yet, so no snap provides a TA. The
directory for hand-copied TAs is empty as well:

```
$ sudo ls /var/snap/mediatek-genio-tee-supplicant/common/lib/optee_armtz/
$
```

## Step 2: look at the example snap

```
docs/examples/optee-hello/
└── snap/snapcraft.yaml
```

The parts of `snapcraft.yaml` that matter for the supplicant:

```yaml
apps:
  hello:
    command: bin/optee_example_hello_world
    plugs: [tee]            # lets the client open /dev/tee0

slots:
  optee-ta:
    interface: content
    content: optee-ta       # must match the supplicant's plug
    read:
      - $SNAP/optee-ta      # holds lib/optee_armtz/ (and usr/lib/tee-supplicant/plugins/)
```

and the end of the `hello` part, which puts the signed TA in place:

```yaml
    override-build: |
      cd hello_world
      make -C ta CROSS_COMPILE=aarch64-linux-gnu- LDFLAGS="" \
        TA_DEV_KIT_DIR="${CRAFT_STAGE}/devkit"
      make -C host CROSS_COMPILE=aarch64-linux-gnu- \
        TEEC_EXPORT="${CRAFT_STAGE}/teec"
      install -D -m 0755 host/optee_example_hello_world \
        "${CRAFT_PART_INSTALL}/bin/optee_example_hello_world"
      # <dir>/lib/optee_armtz is where mediatek-genio-tee-supplicant looks
      # for TAs, the same layout as OP-TEE uses on a root filesystem.
      install -D -m 0444 ta/8aaaf200-2450-11e4-abe2-0002a5d5c51b.ta \
        "${CRAFT_PART_INSTALL}/optee-ta/lib/optee_armtz/8aaaf200-2450-11e4-abe2-0002a5d5c51b.ta"
```

The other two parts (`optee-os`, `optee-client`) only build what the TA needs:
the TA development kit of optee_os 3.19.0 and a static `libteec`. Neither goes
into the snap (`prime: [-devkit]`, `prime: [-teec]`).

## Step 3: build it

On an arm64 machine:

```
$ cd docs/examples/optee-hello
$ snapcraft pack --use-lxd
...
:: make: Entering directory '/root/parts/hello/build/hello_world/ta'
::   OBJCOPY 8aaaf200-2450-11e4-abe2-0002a5d5c51b.stripped.elf
::   SIGN    8aaaf200-2450-11e4-abe2-0002a5d5c51b.ta
...
Packed optee-hello-example_3.19.0_arm64.snap
```

`SIGN` is the signing step. Copy the `.snap` to the board.

## Step 4: install, connect, run

```
$ sudo snap install --dangerous ./optee-hello-example_3.19.0_arm64.snap
optee-hello-example 3.19.0 installed
$ snap connections optee-hello-example
Interface  Plug                     Slot                          Notes
content    -                        optee-hello-example:optee-ta  -
tee        optee-hello-example:tee  -                             -
```

Two connections are needed: `tee` for the app to reach OP-TEE, and `optee-ta`
to give the TA to the supplicant. Neither is automatic for a snap installed
with `--dangerous`. Until the second one is made, OP-TEE OS cannot get the TA:

```
$ sudo snap connect optee-hello-example:tee
$ sudo optee-hello-example.hello
optee_example_hello_world: TEEC_Opensession failed with code 0xffff0008 origin 0x3
$ sudo snap connect mediatek-genio-tee-supplicant:optee-ta optee-hello-example:optee-ta
$ snap connections | grep -E "optee-ta|hello"
content[optee-ta]      mediatek-genio-tee-supplicant:optee-ta  optee-hello-example:optee-ta   manual
tee                    optee-hello-example:tee                 :tee                           manual
```

The TA is now served: it is looked up in the mounted slot, with nothing to
copy. The mount is visible in the service's mount namespace:

```
$ sudo snap run --shell mediatek-genio-tee-supplicant.tee-supplicant -c "ls $SNAP/providers/optee-ta/lib/optee_armtz"
8aaaf200-2450-11e4-abe2-0002a5d5c51b.ta
$ sudo snap run --shell mediatek-genio-tee-supplicant.tee-supplicant -c "grep providers /proc/self/mountinfo" | cut -d" " -f4,5
/optee-ta /snap/mediatek-genio-tee-supplicant/x1/providers/optee-ta
```

and the supplicant was started with `--ta-dir lib/optee_armtz`:

```
$ ps -o args= -p $(pgrep -x tee-supplicant)
/snap/mediatek-genio-tee-supplicant/x1/usr/sbin/tee-supplicant --rpmb-backend=ufs --ufs-rpmb-region=1 --fs-parent-path /var/snap/mediatek-genio-tee-supplicant/common/optee-fs --ta-dir lib/optee_armtz --plugin-path /var/snap/mediatek-genio-tee-supplicant/common/plugins /dev/teepriv0
```

Run the application. It needs root, because `/dev/tee0` is `root:root 0600`:

```
$ sudo optee-hello-example.hello
Invoking TA to increment 42
TA incremented value to 43
$ optee-hello-example.hello
optee_example_hello_world: TEEC_InitializeContext failed with code 0xffff0008
```

The TA was loaded by OP-TEE OS from the file the supplicant served.

## Step 5: ship a new revision with more TAs

Installing a new revision of the app snap keeps the connection, and the
supplicant is not restarted. A TA that the new revision adds is found by the
next request. To show it, the snap was first installed as a revision without
the TA and connected, then refreshed to the revision that has it. The process
ID of the supplicant is the same before and after:

```
$ snap list optee-hello-example | tail -1
optee-hello-example  3.19-empty  x2   -         -          -
$ sudo optee-hello-example.hello
optee_example_hello_world: TEEC_Opensession failed with code 0xffff0008 origin 0x3
$ pgrep -x tee-supplicant
94168
$ sudo snap install --dangerous ./optee-hello-example_3.19.0_arm64.snap
optee-hello-example 3.19.0 installed
$ snap list optee-hello-example | tail -1
optee-hello-example  3.19.0   x3   -         -          -
$ sudo optee-hello-example.hello
Invoking TA to increment 42
TA incremented value to 43
$ pgrep -x tee-supplicant
94168
$ snap connections | grep optee-ta
content[optee-ta]      mediatek-genio-tee-supplicant:optee-ta  optee-hello-example:optee-ta   manual
```

## Step 6: what happens without the connection

Disconnecting stops the TA from being served at once:

```
$ sudo snap disconnect mediatek-genio-tee-supplicant:optee-ta optee-hello-example:optee-ta
$ sudo optee-hello-example.hello
optee_example_hello_world: TEEC_Opensession failed with code 0xffff0008 origin 0x3
```

`0xffff0008` is `TEEC_ERROR_ITEM_NOT_FOUND` and origin `0x3` is the TEE: OP-TEE
OS asked the supplicant for the TA and it was not there. Connect again and it
works again:

```
$ sudo snap connect mediatek-genio-tee-supplicant:optee-ta optee-hello-example:optee-ta
$ sudo optee-hello-example.hello
Invoking TA to increment 42
TA incremented value to 43
```

## Adapting it to your own TA

1. Build the TA against the OP-TEE release of the board and sign it with your
   key. The file must be named `<uuid>.ta`, with the UUID your TA declares
   (`TA_UUID` / `BINARY` in the TA's makefile).
2. In your `snapcraft.yaml`:
   - install the `.ta` into `<dir>/lib/optee_armtz/` of your snap (and plugins
     into `<dir>/usr/lib/tee-supplicant/plugins/`);
   - add the `optee-ta` slot shown in step 2 with `read: [$SNAP/<dir>]`;
   - give the application the `tee` plug.
3. Install your snap and make the two connections of step 4.
4. If your snap needs TA storage or RPMB, nothing else changes: it is the
   supplicant that reaches the RPMB.

Things to know:

- **Auto-connection.** snapd only auto-connects a content interface between
  snaps of the same publisher (the base declaration for `content` allows
  auto-connection only when the plug and slot publishers match), so with snaps
  from different publishers the connection above is done by hand, or declared
  in the gadget's `connections` (not tested here). The `tee` plug is never
  auto-connected.
- **Two snaps, one UUID: do not do it.** If a TA with the same file name is
  also in the hand-copied directory or in another provider, the supplicant
  uses the first one it finds and says nothing. The search order is the
  hand-copied directory, then `optee-ta`, `optee-ta-2`, ..., then `xtest`,
  `xtest-2`, ....

  snapd mounts the provider that was **connected first** at `providers/optee-ta`
  and the next one at `providers/optee-ta-2`, so the winner depends on the
  order of the connections. Two snaps that ship the same UUID with different
  content (here a good TA and a file that is not a TA) give:

  ```
  # good snap connected first, then the bad one
  providers/optee-ta: 3fb19ffe        (good)
  providers/optee-ta-2: 6e0a38a5      (bad)
  $ sudo optee-hello-example.hello
  TA incremented value to 43

  # bad snap connected first, then the good one
  providers/optee-ta: 6e0a38a5        (bad)
  providers/optee-ta-2: 3fb19ffe      (good)
  $ sudo optee-hello-example.hello
  optee_example_hello_world: TEEC_Opensession failed with code 0xffff000f origin 0x3
  ```

  (The numbers are the first 8 hex digits of the md5 of the file.) Give each
  TA a UUID of its own. A failure with `0xffff000f` instead of `0xffff0008` is
  a sign that another file with the same name was served. At most four
  providers per plug are searched.
- **Plugins** (`usr/lib/tee-supplicant/plugins/<uuid>.plugin`) are loaded when
  the supplicant starts and not later. The connect hook restarts the service
  when a snap with a plugin is connected, so a plugin works after the connect.
  After a disconnect the plugin stays loaded, and its link stays in
  `/var/snap/mediatek-genio-tee-supplicant/common/plugins`, until the service
  restarts; after a provider refresh, restart it too:
  `sudo snap restart mediatek-genio-tee-supplicant`.
- **The x-test snap** exports the older `xtest` content with a different
  directory layout and goes to a different plug of this snap; see
  [x-test.md](x-test.md).
- **Without a snap**, for quick experiments, copy a signed `.ta` as root into
  `/var/snap/mediatek-genio-tee-supplicant/common/lib/optee_armtz/` (and
  plugins into `.../common/plugins/`). That directory is searched first, so a
  TA there wins over the same UUID from a snap. With the snap disconnected, the
  TA is served from the copy, and it stops when the copy is removed:

  ```
  $ sudo snap disconnect mediatek-genio-tee-supplicant:optee-ta optee-hello-example:optee-ta
  $ sudo cp /snap/optee-hello-example/current/optee-ta/lib/optee_armtz/8aaaf200-2450-11e4-abe2-0002a5d5c51b.ta /var/snap/mediatek-genio-tee-supplicant/common/lib/optee_armtz/
  $ sudo optee-hello-example.hello
  Invoking TA to increment 42
  TA incremented value to 43
  $ sudo rm /var/snap/mediatek-genio-tee-supplicant/common/lib/optee_armtz/*.ta
  $ sudo optee-hello-example.hello
  optee_example_hello_world: TEEC_Opensession failed with code 0xffff0008 origin 0x3
  ```

## Troubleshooting

| Symptom | Check |
|---------|-------|
| `TEEC_InitializeContext failed with code 0xffff0008` | run as root; `/dev/tee0` is `root:root 0600` |
| `TEEC_Opensession failed with code 0xffff0008 origin 0x3` | the TA is not served: `snap connections`, then look in the service's mount namespace (`sudo snap run --shell mediatek-genio-tee-supplicant.tee-supplicant -c "ls $SNAP/providers/*/lib/optee_armtz"`); the TA must be in the directory the slot exports, in `lib/optee_armtz/`, and its file name must be the TA's UUID |
| `TEEC_Opensession` fails with `0xffff000f` or another code from origin `0x3` | OP-TEE OS rejected the file it got: wrong signing key, built for another OP-TEE release, or another file with the same name was served (see "Two snaps, one UUID") |
| the TA is mounted but the session still fails | `snap services` and `snap logs mediatek-genio-tee-supplicant`: the supplicant must be running |
| a TA from a snap is not the one that runs | the same UUID is also in the hand-copied directory or in an earlier provider, see above |
