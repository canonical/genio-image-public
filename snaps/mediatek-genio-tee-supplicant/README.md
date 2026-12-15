# mediatek-genio-tee-supplicant

OP-TEE `tee-supplicant` for MediaTek Genio boards, as a standalone snap.

OP-TEE OS needs the supplicant for RPMB and secure storage, and to load TAs
that are not built into OP-TEE OS. Ubuntu Core boot and FDE do not: the FDE TA
is an early TA and runs without it. So the supplicant is a separate, optional
snap instead of part of the gadget (PEB-2174).

## What it is

- optee_client 3.19.0 with MediaTek's UFS RPMB support, built from the patches
  in `patches/` (the same as the `optee-client-mediatek-genio` deb).
- A daemon that waits for `/dev/teepriv0`, picks the eMMC or UFS RPMB backend
  from the device holding the system data, and starts `tee-supplicant`.
- Two content plugs, `optee-ta` and `xtest`, through which other snaps provide
  TAs and supplicant plugins.

## Usage

```
sudo snap install --devmode --dangerous ./mediatek-genio-tee-supplicant_*.snap
snap logs -f mediatek-genio-tee-supplicant
```

Optional overrides:

```
sudo snap set mediatek-genio-tee-supplicant backend=ufs ufs-rpmb-region=1
```

- `backend`: `auto` (default), `emmc` or `ufs`.
- `ufs-rpmb-region`: `auto` (default), `0` or `1`. It must match the board's
  OP-TEE OS (`CFG_MTK_RPMB_UFS_REG1`); a mismatch fails every RPMB access with
  `TEEC_ERROR_SECURITY`. `auto` picks 1 on Genio 720/520.

Secure storage lives under `/var/snap/mediatek-genio-tee-supplicant/common/`.

## Documentation

- [docs/x-test.md](docs/x-test.md): test OP-TEE with the x-test snap.
- [docs/user-ta.md](docs/user-ta.md): ship your own TA in an application snap.
  The example snap is in [docs/examples/optee-hello](docs/examples/optee-hello).

## Layout

```
patches/    supplicant patches applied to optee_client 3.19.0 (UFS RPMB support)
snap/       snapcraft.yaml and the configure and connect hooks
wrapper/    tee-supplicant-wrapper (the service)
docs/       how-to documents and the example application snap
```

## Limitations

The snap is `devmode` because snapd has no interface for the RPMB device
nodes (`/dev/mmcblk*rpmb`, `/dev/bsg/ufs-bsg*`); the `tee` interface only
covers `/dev/tee*` and `/dev/teepriv*`, and the supplicant also needs
`capability sys_rawio`. Strict confinement needs a new snapd interface.
