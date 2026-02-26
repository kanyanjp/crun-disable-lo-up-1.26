# crun 1.26: Disable Automatic `lo` Bring-Up

This repository is based on `crun` tag `1.26` and applies one behavior change only.

## Change

In `container_init_setup()` (`src/libcrun/container.c`), the call to
`libcrun_configure_network(container, err)` is commented out.

Effect:
- When a new network namespace is created, `crun` no longer auto-enables
  loopback (`lo`).

## Patch

The exact code change is provided as:

- `patches/disable-lo-up-1.26.patch`

Apply with:

```bash
git apply patches/disable-lo-up-1.26.patch
```
