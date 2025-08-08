# Zed REST Client

- Original Specification created by JetBrains [http](https://github.com/JetBrains/http-request-in-editor-spec/blob/master/spec.md)
- I've only used http files in VSCode via [REST Client](https://github.com/Huachao/vscode-restclient)

## TODO

- [ ] Zed extension in git submodule
  - Submodule needed for the Zed extension list
  - Tasks go in the tasks.json file (cannot be defined in code)
  - TreeSitter:
    - [tree-sitter-http](https://github.com/rest-nvim/tree-sitter-http)
    - [kulala-ls/tree-sitter](https://github.com/mistweaverco/kulala-ls/tree/main/pkg/tree-sitter)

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
  - Take inspiration from [kulala-ls](https://github.com/mistweaverco/kulala-ls)
