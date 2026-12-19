<!-- written by scripts/status-collect on 2026-12-19T09:09:21Z -->
The Worker fails its probe in 679 run(s) in a row, since 2026-10-15T09:27:18Z. worker-down opens at 2 runs in a row over 50 minutes or more.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to https://*.githubusercontent.com. A target with no `latest` must answer 404.

| target | probe | HTTP | expected | seconds | result |
| --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 0.293958 | ok |
| aarch64-alarm | package | 302 | 302 | 0.266536 | ok |
| aarch64-aur | db | 302 | 302 | 0.341303 | ok |
| aarch64-aur | package | 302 | 302 | 0.151243 | ok |
| aarch64-core | db | 302 | 302 | 0.338057 | ok |
| aarch64-core | package | 302 | 302 | 0.114714 | ok |
| aarch64-extra | db | 302 | 302 | 0.272693 | ok |
| aarch64-extra | package | 302 | 302 | 0.114772 | ok |
| armv7h-alarm | db | 302 | 302 | 0.222833 | ok |
| armv7h-alarm | package | 302 | 302 | 0.170609 | ok |
| armv7h-aur | db | 302 | 302 | 0.342628 | ok |
| armv7h-aur | package | 302 | 302 | 0.127715 | ok |
| armv7h-core | db | 302 | 302 | 0.265134 | ok |
| armv7h-core | package | 302 | 302 | 0.102587 | ok |
| armv7h-extra | db | 302 | 302 | 0.222941 | ok |
| armv7h-extra | package | 302 | 302 | 0.110956 | ok |
| loong64-core | db | 302 | 302 | 0.231854 | ok |
| loong64-core | package | 302 | 302 | 0.137111 | ok |
| loong64-extra | db | 302 | 302 | 0.238292 | ok |
| loong64-extra | package | 302 | 302 | 0.136433 | ok |
| powerpc-base | db | 302 | 404 | 0.247488 | HTTP 302, expected 404 |
| powerpc-base-any | db | 302 | 404 | 0.185424 | HTTP 302, expected 404 |
| powerpc64-base | db | 302 | 404 | 0.259464 | HTTP 302, expected 404 |
| powerpc64-base-any | db | 302 | 404 | 0.245552 | HTTP 302, expected 404 |
| powerpc64le-base | db | 302 | 404 | 0.223464 | HTTP 302, expected 404 |
| powerpc64le-base-any | db | 302 | 404 | 0.256694 | HTTP 302, expected 404 |
| riscv64-core | db | 302 | 302 | 0.248924 | ok |
| riscv64-core | package | 302 | 302 | 0.127169 | ok |
| riscv64-extra | db | 302 | 302 | 0.283314 | ok |
| riscv64-extra | package | 302 | 302 | 0.130724 | ok |
| x86_64-core | db | 302 | 302 | 0.240126 | ok |
| x86_64-core | package | 302 | 302 | 0.197726 | ok |
| x86_64-extra | db | 302 | 302 | 0.262893 | ok |
| x86_64-extra | package | 302 | 302 | 0.130604 | ok |
| x86_64-multilib | db | 302 | 302 | 0.218753 | ok |
| x86_64-multilib | package | 302 | 302 | 0.100263 | ok |

reproduce:

```bash
curl --connect-timeout 10 --max-time 30 -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" "https://ghcr.mirror.archlinux.pkgforge.dev/powerpc/base/base.db"
```

This issue closes itself when the Worker passes its probes again.
