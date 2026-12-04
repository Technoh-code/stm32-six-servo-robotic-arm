# CubeIDE project files in this repository

## What the archive contained

The source folder `Robotic_Arm_Testing/` contained `Core/`, `Drivers/`, the `.ioc`,
the linker script and a `Debug/` tree, but the Eclipse descriptors were stored one
level above it, with the project name as a prefix:

```
Code/
├─ Robotic_Arm_Testing/
│  ├─ Core/
│  ├─ Drivers/
│  ├─ Robotic_Arm_Testing.ioc
│  └─ STM32L053R8TX_FLASH.ld
├─ Robotic_Arm_Testing.project
├─ Robotic_Arm_Testing.cproject
└─ Robotic_Arm_Testing.mxproject
```

In that layout the `.cproject` source entries (`Core`, `Drivers`) do not resolve,
because the descriptors are not in the folder that contains those directories.

## What this repository does

The descriptors were copied into `firmware/` and renamed to the names Eclipse
requires:

| Archive name | Staged path |
|---|---|
| `Robotic_Arm_Testing.project` | `firmware/.project` |
| `Robotic_Arm_Testing.cproject` | `firmware/.cproject` |
| `Robotic_Arm_Testing.mxproject` | `firmware/.mxproject` |

`firmware/` also contains `Core/`, `Drivers/`, the `.ioc` and the linker script, so
importing `firmware/` as an existing project now resolves the source folders.

The XML content is unchanged. No compiler option, include path, source entry or
linker setting was edited.

## Excluded from the repository

- `Debug/` — generated object files, dependency files, ELF/BIN, map/list and Makefiles.
- `.settings/` — local IDE settings.
- `Robotic_Arm_Testing Debug.launch` — local debug launch configuration containing a
  machine-specific user path.

## Importing

1. STM32CubeIDE → **File → Import → General → Existing Projects into Workspace**.
2. Select the `firmware/` directory.
3. The project appears as `Robotic_Arm_Testing`; build for the Debug configuration.

If CubeIDE reports a stale configuration, close the project, delete only the local
`Debug/` directory (if one was generated) and rebuild.
