# stratum-demo-target

Test repository for the Stratum GitHub Action. `main` is clean.

- PR `demo/vulnerable`: adds `requirements.txt` pinning `PyYAML==5.3` (CVE-2020-14343, critical). The Stratum check must fail.
- PR `demo/clean`: edits this README only. The Stratum check must pass.

The vulnerable file exists only on the `demo/vulnerable` branch, created with:

```sh
git switch -c demo/vulnerable && echo 'PyYAML==5.3' > requirements.txt && git add requirements.txt && git commit -m "demo: vulnerable dependency"
```
