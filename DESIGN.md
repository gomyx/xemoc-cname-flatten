# xemoc-cname-flatten design notes

These design notes explain why xemoc-cname-flatten keeps its cname flatten report sorted, small and free of runtime dependencies.

Covers cname flatten for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A CNAME cannot coexist with other records at the same name, so this case is handled explicitly.
