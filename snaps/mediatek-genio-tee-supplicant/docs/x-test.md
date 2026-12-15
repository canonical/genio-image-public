# Testing OP-TEE with the x-test snap

[x-test](https://snapcraft.io/x-test) packages OP-TEE's `xtest` regression
suite together with the unsigned test TAs it needs. This page shows how to run
it against `mediatek-genio-tee-supplicant`, so that the tests exercise the
real RPMB of a Genio board (eMMC or UFS).

Why this is needed: `xtest` does secure storage and TA loading through
OP-TEE OS, and OP-TEE OS asks the normal world supplicant for both. Without a
supplicant the storage tests hang.

Every command and output below was run with the snap of this tree on a Genio
520 EVK (UFS, Secure Boot) with Ubuntu Core 24 and OP-TEE OS 3.19. Process IDs
and revision numbers differ between runs.

## How the two snaps fit together

```
x-test                              mediatek-genio-tee-supplicant
  slot xtest-319-rpmb  <----------  plug xtest   (TAs + supplicant plugins)
  slot xtest-319-rpmb  <--+
  plug xtest  (xtest binary, libs)
```

- x-test exports two content slots per OP-TEE release: `xtest-<release>` and
  `xtest-<release>-rpmb`. The difference is the supplicant that x-test bundles
  in each (software RPMB emulation or the real RPMB). The TAs and the plugin
  are the same, and this snap's own supplicant is the one that runs, so either
  works; the `-rpmb` slot is the one that matches what is being tested.
- x-test's own plug `xtest` brings the `xtest` binary into x-test.
- The supplicant's plug `xtest` brings the test TAs and the supplicant plugin
  into the supplicant. Both plugs connect to the same slot.
- x-test also ships its own `tee-supplicant` service. It is disabled by
  default and must stay disabled: only one supplicant can serve
  `/dev/teepriv0`.

## 1. Check the board

OP-TEE OS release (it selects the x-test slot):

```
$ sudo journalctl -k -b | grep "optee: revision"
Dec 14 14:02:27 genio-520-evk kernel: optee: revision 3.19 (e1468b58)
```

(`dmesg` also works until the kernel log buffer has wrapped.) Device nodes:

```
$ ls /dev/tee0 /dev/teepriv0
/dev/tee0
/dev/teepriv0
```

## 2. Install the snaps

x-test has one channel per Ubuntu Core release. OP-TEE 3.x needs the `22`
channel; the `24` channel only has OP-TEE 4.x slots (`xtest-400` and up).

```
$ sudo snap install x-test --channel=22/stable
x-test (22/stable) 3.x from chunAnWu (kiya956) installed
$ snap list x-test mediatek-genio-tee-supplicant
Name                           Version  Rev  Tracking   Publisher  Notes
mediatek-genio-tee-supplicant  3.19.0   x1   -          -          devmode
x-test                         3.x      20   22/stable  kiya956    -
```

(The supplicant is installed first, as in step 1 of [user-ta.md](user-ta.md):
`sudo snap install --devmode --dangerous ./mediatek-genio-tee-supplicant_3.19.0_arm64.snap`.)
It starts on install and picks the RPMB backend from the board:

```
$ sudo snap logs mediatek-genio-tee-supplicant
tee-supplicant: ufs RPMB backend (--ufs-rpmb-region=1)
Using device /dev/teepriv0.
```

## 3. Connect

```
$ sudo snap connect x-test:xtest x-test:xtest-319-rpmb
$ sudo snap connect x-test:tee
$ pgrep -x tee-supplicant
94168
```

The plugin test needs the supplicant's own `xtest` plug as well. Before it is
connected, the test fails:

```
$ sudo x-test.xtest -t regression 1033
regression_1033 FAILED first error at /build/x-test/parts/tee-kit/build/optee_test/host/xtest/regression_1000.c:2396
$ sudo snap connect mediatek-genio-tee-supplicant:xtest x-test:xtest-319-rpmb
$ pgrep -x tee-supplicant
100873
```

The process ID changed: the `xtest` slot ships a supplicant plugin, which is
only read when the supplicant starts, so the connect hook restarts the service.
x-test's own service stays disabled:

```
$ snap connections | grep -E "xtest|x-test"
content[xtest]         mediatek-genio-tee-supplicant:xtest     x-test:xtest-319-rpmb          manual
content[xtest]         x-test:xtest                            x-test:xtest-319-rpmb          manual
network                x-test:network                          :network                       -
network-bind           x-test:network-bind                     :network-bind                  -
tee                    x-test:tee                              :tee                           manual
$ snap services
Service                                       Startup   Current   Notes
mediatek-genio-tee-supplicant.tee-supplicant  enabled   active    -
mediatek-genio-vcodec.mdpd                    disabled  inactive  -
mediatek-genio-vcodec.vpud                    enabled   active    -
x-test.tee-supplicant                         disabled  inactive  -
$ ls -l /var/snap/mediatek-genio-tee-supplicant/common/plugins
f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin -> /snap/mediatek-genio-tee-supplicant/x1/providers/xtest/usr/lib/tee-supplicant/plugins/f07bfc66-958c-4a15-99c0-260e4e7375dd.plugin
```

## 4. Run the tests

`/dev/tee0` is only accessible to root, so run `xtest` with `sudo`.

The tests that need the supplicant, picked from the regression suite:

| Test | What it covers |
|------|----------------|
| `1033` | supplicant plugin framework (needs the plugin from the slot) |
| `2001` | TCP socket API (needs a TA loaded through the supplicant) |
| `6001` .. `6009` | persistent object storage, on REE FS and on RPMB |

```
$ sudo x-test.xtest -t regression 1033 6001 6005
...
  regression_6001.3 OK
  regression_6001 OK
* regression_6005 Test TEE_SeekObjectData
o regression_6005.1 Storage id: 00000001
  regression_6005.1 OK
o regression_6005.2 Storage id: 80000000
  regression_6005.2 OK
o regression_6005.3 Storage id: 80000100
  regression_6005.3 OK
  regression_6005 OK
+-----------------------------------------------------
Result of testsuite regression filtered by "1033":
Result of testsuite regression filtered by "6001":
Result of testsuite regression filtered by "6005":
regression_1033 OK
regression_6001 OK
regression_6005 OK
+-----------------------------------------------------
56 subtests of which 0 failed
3 test cases of which 0 failed
97 test cases were skipped
TEE test application done!
```

Storage id `80000100` is `TEE_STORAGE_PRIVATE_RPMB`: that sub-test went
through the supplicant to the real RPMB. `00000001` is the default
`TEE_STORAGE_PRIVATE` and `80000000` is `TEE_STORAGE_PRIVATE_REE` (stored in
files below `/var/snap/mediatek-genio-tee-supplicant/common/optee-fs`).

To run the whole suite (about four minutes):

```
$ sudo x-test.xtest -t regression
```

Result of the full run on the board used for this page:

```
regression_8102 OK
regression_8103 OK
+-----------------------------------------------------
26968 subtests of which 0 failed
100 test cases of which 0 failed
0 test cases were skipped
TEE test application done!
```

## 5. Disconnect

```
$ sudo snap disconnect mediatek-genio-tee-supplicant:xtest
$ sudo x-test.xtest -t regression 2001
/build/x-test/parts/tee-kit/build/optee_test/host/xtest/regression_2000.c:289: xtest_teec_open_session( &session, &socket_ta_uuid, ((void *)0), &ret_orig) has an unexpected value: 0xffff0008 = TEEC_ERROR_ITEM_NOT_FOUND, expected 0x0 = TEEC_SUCCESS
regression_2001 FAILED
```

The supplicant stops serving the TAs at once. A plugin that is already loaded
stays loaded, and its link stays in
`/var/snap/mediatek-genio-tee-supplicant/common/plugins`, until the service
restarts:

```
$ ls /var/snap/mediatek-genio-tee-supplicant/common/plugins | wc -l
1
$ sudo snap restart mediatek-genio-tee-supplicant
Restarted.
$ ls /var/snap/mediatek-genio-tee-supplicant/common/plugins | wc -l
0
$ sudo x-test.xtest -t regression 1033
regression_1033 FAILED first error at /build/x-test/parts/tee-kit/build/optee_test/host/xtest/regression_1000.c:2396
```

## Troubleshooting

| Symptom | Cause |
|---------|-------|
| `regression_6001 OK` with `0 subtests of which 0 failed`, and `init_storage_info() failed` before it | the storage TA was not served: the supplicant's `xtest` plug is not connected, or it is connected to a different release than the board's OP-TEE. The test shows `OK` although nothing ran |
| `TEEC_ERROR_ITEM_NOT_FOUND` (0xffff0008) in `xtest` | same: a TA or plugin the test needs is not served |
| a storage test hangs (it printed `* regression_6001 Test TEE_CreatePersistentObject` and nothing else) | no supplicant is serving `/dev/teepriv0`: check `snap services` and `snap logs mediatek-genio-tee-supplicant`. OP-TEE OS waits for it forever, so stop the test with Ctrl-C |
| `TEEC_ERROR_SECURITY` (0xffff000f) on storage | seen when OP-TEE OS rejects a file it was given, see [user-ta.md](user-ta.md). On a UFS board it may also mean that the UFS RPMB region does not match the board's OP-TEE OS (`sudo snap set mediatek-genio-tee-supplicant ufs-rpmb-region=0` or `1`); that second cause is from the packaging notes of the deb and was not reproduced here, because trying a wrong region on a board risks its RPMB |
| `snap connect` says `no such slot` | wrong x-test channel or release, see step 2 and the list of slots with `snap connections x-test` |

Connecting both the `-rpmb` and the plain slot of a release to the same plug
works (`2001` and `6001` pass), since they contain the same TAs, but there is
no reason to: the first one that was connected is used.
