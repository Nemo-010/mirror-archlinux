<!-- written by scripts/status-collect on 2026-12-05T18:02:56Z -->
The Worker fails its probe in 567 run(s) in a row, since 2026-10-15T09:27:18Z. worker-down opens at 2 runs in a row over 50 minutes or more.

Worker: https://ghcr.mirror.archlinux.pkgforge.dev. Each probe is a GET with no redirect followed. A target with `latest` must answer 302 to https://*.githubusercontent.com. A target with no `latest` must answer 404.

| target | probe | HTTP | expected | seconds | result |
| --- | --- | --- | --- | --- | --- |
| aarch64-alarm | db | 302 | 302 | 0.300683 | ok |
| aarch64-alarm | package | 302 | 302 | 0.181325 | ok |
| aarch64-aur | db | 302 | 302 | 0.297448 | ok |
| aarch64-aur | package | 302 | 302 | 0.215623 | ok |
| aarch64-core | db | 302 | 302 | 0.283583 | ok |
| aarch64-core | package | 302 | 302 | 0.194300 | ok |
| aarch64-extra | db | 302 | 302 | 0.253058 | ok |
| aarch64-extra | package | 302 | 302 | 0.148756 | ok |
| armv7h-alarm | db | 302 | 302 | 0.303311 | ok |
| armv7h-alarm | package | 302 | 302 | 0.161135 | ok |
| armv7h-aur | db | 302 | 302 | 0.233487 | ok |
| armv7h-aur | package | 302 | 302 | 0.276947 | ok |
| armv7h-core | db | 302 | 302 | 0.265464 | ok |
| armv7h-core | package | 302 | 302 | 0.179890 | ok |
| armv7h-extra | db | 302 | 302 | 0.260459 | ok |
| armv7h-extra | package | 302 | 302 | 0.253253 | ok |
| loong64-core | db | 302 | 302 | 0.270932 | ok |
| loong64-core | package | 302 | 302 | 0.279665 | ok |
| loong64-extra | db | 302 | 302 | 0.237206 | ok |
| loong64-extra | package | 302 | 302 | 0.242016 | ok |
| powerpc-base | db | 302 | 404 | 0.266035 | HTTP 302, expected 404 |
| powerpc-base-any | db | 302 | 404 | 0.252201 | HTTP 302, expected 404 |
| powerpc64-base | db | 302 | 404 | 0.285124 | HTTP 302, expected 404 |
| powerpc64-base-any | db | 302 | 404 | 0.345064 | HTTP 302, expected 404 |
| powerpc64le-base | db | 302 | 404 | 0.284267 | HTTP 302, expected 404 |
| powerpc64le-base-any | db | 302 | 404 | 0.304979 | HTTP 302, expected 404 |
| riscv64-core | db | 302 | 302 | 0.300571 | ok |
| riscv64-core | package | 302 | 302 | 0.137525 | ok |
| riscv64-extra | db | 302 | 302 | 0.300307 | ok |
| riscv64-extra | package | 302 | 302 | 0.132521 | ok |
| x86_64-core | db | 302 | 302 | 0.253000 | ok |
| x86_64-core | package | 302 | 302 | 0.254994 | ok |
| x86_64-extra | db | 302 | 302 | 0.317271 | ok |
| x86_64-extra | package | 302 | 302 | 0.139361 | ok |
| x86_64-multilib | db | 302 | 302 | 0.259682 | ok |
| x86_64-multilib | package | 302 | 302 | 0.151826 | ok |

reproduce:

```bash
curl --connect-timeout 10 --max-time 30 -sS -o /dev/null -w "%{http_code} %{redirect_url}\n" "https://ghcr.mirror.archlinux.pkgforge.dev/powerpc/base/base.db"
```

This issue closes itself when the Worker passes its probes again.
