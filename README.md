# LineageOS for PCs: updates

What the "System updates" app (PcInstaller on an installed system) reads when it checks for updates:
`updates.json`, fetched from
`https://raw.githubusercontent.com/mateusseiboth/lineage-pc-updates/main/updates.json`.

```json
{
  "format": 1,
  "updates": {
    "gapps": {"version": "20261127-1218", "build": "1795794498", "url": "https://...", "size": 0, "sha256": "..."}
  },
  "patches": [
    {"name": "two-screens", "version": "20261128-0900", "build": "1795794498",
     "description": "Smoother with two screens", "url": "https://github.com/.../releases/download/...",
     "size": 0, "sha256": "..."}
  ]
}
```

- `updates`: the latest update package of each edition (`gapps`, `microg`, `none`). `build` is the new
  system's `ro.system.build.date.utc`: the app offers it when it is newer than the running system's.
  Update packages are published on SourceForge (`url`).
- `patches`: small fixes for one build (`build`), published as release assets of this repository. The app
  offers the ones made for the running build that are not applied yet.
- `size` and `sha256` are the package file's. The package itself is signed by the builder's key and checked
  again when applied; this file only says where to find it.

The package format is in the device tree: `device/pc/pc_x86_64/docs/UPDATES.md`
([android_device_pc_x86_64](https://github.com/mateusseiboth/android_device_pc_x86_64)).
