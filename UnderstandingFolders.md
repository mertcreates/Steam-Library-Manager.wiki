### Steam Folder Structure
- `Steam Library/`
    - `Steam.dll`
    - `SteamApps/`
      - `common/`
        - `<App installdir>/`
      - `downloading/`
        - `<AppID>/`
        - `state_<AppID>_<?UnknownID?>.patch`
      - `shadercache/`
        - `<AppID>/`
      - `temp/`
        - `<AppID>/`
      - `workshop/`
        - `content/`
          - `<AppID>/`
            - `<WorkshopItemID>/`
        - `downloads/`
          - `<AppID>/`
            - `<WorkshopItemID>/`
        - `temp/`
          - `<AppID>/`
            - `<WorkshopItemID>/`
        - `appworkshop_<AppID>.acf`
      - `appmanifest_<AppID>.acf`

### Steam Library Manager Folder Structure (After v1.5)
- `SLM Library/`
  - [`SteamApps/`](#steam-folder-structure)
    - `<AppID>.zip`
  - `SteamBackups/`

### Steam Library Manager Folder Structure (Before v1.5)
- [`SLM Library/`](#steam-folder-structure)
    - `SteamApps/`
      - `<AppID>.zip`