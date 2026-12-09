> **Moved.** This guard is now `corral` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# corral

**Archive extraction that can't escape its target directory — "Zip Slip" proven blocked both ways in CI.**

An archive entry named `../../etc/cron.d/x` (or an absolute path, or a symlink)
makes a naive extractor write *outside* the directory you chose — overwriting
files anywhere the process can reach. `corral` shows the escape **actually
happening**, then shows a confined extractor refusing it while still unpacking
benign archives — on every push.

```
extract_unsafe(tar["../../escaped.txt"], dest)  ─► writes ../../escaped.txt outside dest  → ESCAPE (the risk)
extract_safe(  tar["../../escaped.txt"], dest)  ─► UnsafeEntry, nothing written outside    → REFUSED
extract_safe(  tar["/tmp/abs.txt"], dest)       ─► UnsafeEntry (absolute path)             → REFUSED
extract_safe(  tar["a.txt","sub/b.txt"], dest)  ─► both files under dest, contents intact  → OK
```

## How it works

[`corral.py`](corral.py):

- **`extract_safe(fileobj, dest)`** — for every member it refuses symlink/
  hardlink members and absolute paths, then resolves the final path with
  `os.path.realpath` and confirms it is inside `dest` before writing. A `..`
  traversal resolves outside `dest` and is rejected with `UnsafeEntry`.
- **`extract_unsafe`** — joins member names to `dest` with no check, included
  only to demonstrate the escape in the tests.

Confining the *resolved* path — rather than string-matching for `..` — is what
makes this robust against tricks like `foo/../../bar`.

## Run it

Requires Docker.

```bash
bash tests/run_zipslip.sh
```

Expected tail:

```
 corral zip-slip: 7 passed, 0 failed
```

## Layout

```
corral.py            extract_safe (confined) + extract_unsafe (the demo)
tests/test_corral.py the two-way proof (escape demonstrated, then refused; benign archive extracts)
tests/run_zipslip.sh runs it in a pinned Python image
.github/workflows/   CI: the zip-slip proof + shellcheck
```

## Limits (what this does and does not prove)

- **Prefer the stdlib's own filter where you can.** Python 3.12's
  `TarFile.extractall(..., filter="data")` applies equivalent traversal/link/
  device protections and is the recommended default; corral shows the mechanism
  explicitly and works the same way for per-member extraction and for zip files.
- **Links need care beyond refusal.** corral refuses link members outright. If
  you must support symlinks, resolve and confine their *targets* too — a link
  that points outside `dest` is the same escape by another route.
- **Confinement is not a sandbox.** It stops path escape; it does not limit size
  (zip bombs), entry count, or filenames the OS treats specially. Cap total
  extracted size and entry count for untrusted archives.
- **`extract_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
