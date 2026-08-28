## Context

Encountered while setting up nginx on WEB (see [[nginx]]): local `curl http://localhost` returned `403 Forbidden` despite correct standard Unix permissions on the served file.

## Concept: DAC vs MAC — two independent, mandatory-AND layers

Linux has two separate permission systems in play simultaneously, and **both must pass** — either one alone can block access.

**DAC (Discretionary Access Control)** — the traditional `rwx` / owner:group model (`-rw-r--r--`). Called "discretionary" because the file's owner decides who can access it.

**MAC (Mandatory Access Control) — SELinux** — a second, independent layer. It doesn't care who owns the file or what the traditional permission bits say. It asks: _does this process's SELinux identity have policy permission to perform this action on this file's SELinux identity?_ This is enforced system-wide regardless of file ownership — hence "mandatory."

```
Process (context: e.g. httpd_t)
    wants to read
File (context: e.g. httpd_sys_content_t)
    ↓
SELinux policy lookup: is httpd_t → read → httpd_sys_content_t allowed?
    ↓
DAC permissions (rwx) are checked completely separately — passing DAC does NOT bypass this check
```

### The context label

Every process and file gets a context:

```
user:role:type:level
```

In practice, the **type** field is almost always the relevant one day-to-day; the other three fields rarely matter for basic troubleshooting.

## This session's case

**Symptom:**

```
curl http://localhost
→ 403 Forbidden (nginx)
```

File permissions looked correct: `-rw-r--r--. jiangpe jiangpe`.

**Diagnosis:**

```bash
ls -Zd /usr/share/nginx/html
  → system_u:object_r:httpd_sys_content_t:s0   (directory — correct)

ls -Z /usr/share/nginx/html/index.html
  → unconfined_u:object_r:user_home_t:s0       (file — mismatched)
```

The directory had the expected type (`httpd_sys_content_t`), but the file inside it had `user_home_t` — the type it had when it lived in a home directory.

**Root cause:** SELinux type is stored in file metadata and travels _with the file_ when copied (e.g. via `cp` from a home directory) — it is **not** automatically inherited from the destination directory just because the file was moved there. The nginx worker process runs under SELinux domain `httpd_t`. Policy permits `httpd_t` to read files typed `httpd_sys_content_t`, but has no rule permitting it to read `user_home_t` — so even though DAC (644, correct owner) allowed the read, SELinux blocked it, producing 403.

**Fix:**

```bash
sudo restorecon -v /usr/share/nginx/html/index.html
```

`restorecon` restores a file's context to the system-defined default for its _path_, based on SELinux's file-context policy database — rather than manually assigning a type via `chcon`. Manually-set contexts (via `chcon`) are more fragile: they can be lost on a full filesystem relabel, and it's easy to typo or misremember the correct type name. `restorecon` looks up the "correct" answer instead of guessing.

**Verification:** re-ran `ls -Z`, confirmed type changed to `httpd_sys_content_t`; `curl http://localhost` returned 200 afterward.

## Practical takeaway for this project

Any file copied into `/usr/share/nginx/html/` (or any SELinux-labeled service directory) from elsewhere may carry the wrong context and silently cause a 403, even with correct DAC permissions. Options going forward:

- Run `restorecon -Rv <dir>` after adding new content
- Use `cp -Z` at copy time to apply the destination's context immediately
- When something is unexpectedly forbidden despite permissions looking fine, check SELinux context (`ls -Z`) and `journalctl` / `ausearch` for AVC denials before assuming it's a DAC or firewalld issue

## Related Notes

- [[nginx]] — the case this troubleshooting occurred in
- [[Firewalld Zones and Policies]] — the _other_ layer that can independently block access (WEB's own INPUT chain), worth checking alongside SELinux when something is unexpectedly blocked