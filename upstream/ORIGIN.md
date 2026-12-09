# Origin of the files in this directory

The files in this directory are copies of files of SQLite, without any change.
Nobody edits them in this repository.

## Source

| | |
|---|---|
| Project | SQLite, <https://sqlite.org> |
| Canonical repository | <https://sqlite.org/src> (Fossil) |
| Release | 3.55.0 |
| Fossil check-in | `c63252be05c68d554991a6c822b67595ea358916c16f2c27d1c611000e56a985` |
| Git mirror | <https://github.com/sqlite/sqlite>, tag `version-3.55.0` |
| Git commit | `65ceee7c97b1ec3db2c2e76a78f3c254abc1d473`, 2026-12-07 |
| Copied on | 2026-12-09 |

The Fossil check-in is the content of the file `manifest.uuid` at that tag.
The commit of the Git mirror names the same check-in in its message.

## Files

| Path here | Path in SQLite | Bytes | Purpose here |
|---|---|---|---|
| `tool/lemon.c` | `tool/lemon.c` | 186820 | The original generator |
| `tool/lempar.c` | `tool/lempar.c` | 37398 | The original C template |
| `doc/lemon.html` | `doc/lemon.html` | 54293 | The original documentation |
| `src/parse.y` | `src/parse.y` | 76959 | Test input: the SQL grammar of SQLite |
| `test/lemon-test01.y` | `test/lemon-test01.y` | 1954 | Test input: a small grammar |

## Earlier base

Until 2026-12-09 this directory had the files of SQLite 3.54.1: Fossil
check-in `555e07ef33f69a0957d24d8e555b702464a131d6f1607f4c3c1e4551e8e6ca76`,
Git commit `57520227c95396ce39ba6ecaac8d475b78dd3964` of 2026-10-16. SQLite
changed two of the five files between the two releases:

| Path | Change from 3.54.1 to 3.55.0 |
|---|---|
| `tool/lemon.c` | One line removed in `lemon_malloc()`: a test that is never true |
| `tool/lempar.c` | None. The file has the same bytes |
| `doc/lemon.html` | None. The file has the same bytes |
| `src/parse.y` | 12 lines added and 9 lines removed |
| `test/lemon-test01.y` | None. The file has the same bytes |

The templates `tool/lempar.go` and `tool/lempar.rs` are translations of
`lempar.c`. That file did not change, so the two templates did not change.

## Check

`SHA256SUMS` has the SHA-256 checksum of each file. To check the copies:

    cd upstream && sha256sum -c SHA256SUMS

## Terms

SQLite is in the public domain. The files keep their original header
comments.
