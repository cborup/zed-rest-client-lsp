# Zed REST Client

## TODO

- [ ] Zed extension in git submodule
  - Submodule needed for the Zed extension list
  - Tasks go in the tasks.json file (cannot be defined in code)
- [ ] cli helper
  - Select snippet by `ZED_FILE` by `ZED_ROW` note tasks only work on saved files.
  - Execute actual request
    - [ ] Via curl
    - [ ] Via httpie
    - [ ] Via reqwest
    - [ ] Capture output (how to open new tab?)
  - Variables
    - [ ] File variables (Easy)
    - [ ] Prompt variables (in terminal?)
    - [ ] Request variables (only makes sense with chained requests)
- [ ] Language Server
  - Needed for auto install by Zed (kinda evil)
  - Maybe using [auto-lsp](https://crates.io/crates/auto-lsp)
