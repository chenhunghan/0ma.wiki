  The problem: A Tauri app has version in 4 places — package.json,         
  package-lock.json, src-tauri/Cargo.toml, and src-tauri/tauri.conf.json.  
  Release-please's commit matching is based on package path, and           
  release-type: "rust" only watches src-tauri/, missing frontend commits in
   src/.                                                    

  The solution: Use release-type: "node" at package path "." (root).

  - Package path "." — all commits in the repo are considered, no path
  filtering
  - release-type: "node" — natively bumps package.json and
  package-lock.json
  - extra-files — bumps src-tauri/Cargo.toml and src-tauri/tauri.conf.json
  - Cargo.lock — not bumped by release-please; updated automatically when
  cargo build runs in CI

  Config files:

  release-please-config.json:
  {
    "packages": {
      ".": {
        "release-type": "node",
        "extra-files": [
          { "type": "json", "path": "src-tauri/tauri.conf.json",
  "jsonpath": "$.version" },
          { "type": "toml", "path": "src-tauri/Cargo.toml", "jsonpath":
  "$.package.version" }
        ]
      }
    }
  }

  .release-please-manifest.json:
  { ".": "0.4.3" }

  Requires: "version" field in root package.json.

  CI workflow outputs: Use release_created and tag_name (no prefix for root
   package).

  What doesn't work:
  - include-paths — does not exist in release-please, silently ignored
  - cargo-workspace plugin — only works with release-type: "rust", not
  "node"
  - TOML jsonpath array filters for Cargo.lock — known broken for
  [[package]] arrays