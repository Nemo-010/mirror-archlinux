<!-- written by scripts/status-collect on 2026-12-12T11:40:25Z -->
The Worker fails its probe in 620 run(s) in a row, since 2026-10-15T09:27:18Z. worker-down opens at 2 runs in a row over 50 minutes or more.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to https://*.githubusercontent.com. A target with no `latest` must answer 404.

| target | probe | HTTP | expected | seconds | result |
| --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 0.366806 | ok |
| aarch64-alarm | package | 302 | 302 | 0.257949 | ok |
| aarch64-aur | db | 302 | 302 | 0.402994 | ok |
| aarch64-aur | package | 302 | 302 | 0.252160 | ok |
| aarch64-core | db | 302 | 302 | 0.227520 | ok |
| aarch64-core | package | 302 | 302 | 0.245198 | ok |
| aarch64-extra | db | 302 | 302 | 0.248275 | ok |
| aarch64-extra | package | 302 | 302 | 0.221966 | ok |
| armv7h-alarm | db | 302 | 302 | 0.234948 | ok |
| armv7h-alarm | package | 302 | 302 | 0.226456 | ok |
| armv7h-aur | db | 302 | 302 | 0.227644 | ok |
| armv7h-aur | package | 302 | 302 | 0.231383 | ok |
| armv7h-core | db | 302 | 302 | 0.223370 | ok |
| armv7h-core | package | 302 | 302 | 0.237762 | ok |
| armv7h-extra | db | 302 | 302 | 0.283683 | ok |
| armv7h-extra | package | 302 | 302 | 0.239983 | ok |
| loong64-core | db | 302 | 302 | 0.218997 | ok |
| loong64-core | package | 302 | 302 | 0.231144 | ok |
| loong64-extra | db | 302 | 302 | 0.230317 | ok |
| loong64-extra | package | 302 | 302 | 0.253920 | ok |
| powerpc-base | db | 302 | 404 | 0.266284 | HTTP 302, expected 404 |
| powerpc-base-any | db | 302 | 404 | 0.226715 | HTTP 302, expected 404 |
| powerpc64-base | db | 302 | 404 | 0.224070 | HTTP 302, expected 404 |
| powerpc64-base-any | db | 302 | 404 | 0.225191 | HTTP 302, expected 404 |
| powerpc64le-base | db | 302 | 404 | 0.244052 | HTTP 302, expected 404 |
| powerpc64le-base-any | db | 302 | 404 | 0.234727 | HTTP 302, expected 404 |
| riscv64-core | db | 302 | 302 | 0.222819 | ok |
| riscv64-core | package | 302 | 302 | 0.229755 | ok |
| riscv64-extra | db | 302 | 302 | 0.238244 | ok |
| riscv64-extra | package | 302 | 302 | 0.223429 | ok |
| x86_64-core | db | 302 | 302 | 0.234272 | ok |
| x86_64-core | package | 302 | 302 | 0.229078 | ok |
| x86_64-extra | db | 302 | 302 | 0.441733 | ok |
| x86_64-extra | package | 302 | 302 | 0.251293 | ok |
| x86_64-multilib | db | 302 | 302 | 0.439969 | ok |
| x86_64-multilib | package | 302 | 302 | 0.244643 | ok |

reproduce:

```bash
curl --connect-timeout 10 --max-time 30 -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" "https://ghcr.mirror.archlinux.pkgforge.dev/powerpc/base/base.db"
```

This issue closes itself when the Worker passes its probes again.
