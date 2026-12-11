# CoreDash

CoreDash measures LCP, INP, CLS, FCP and TTFB from real users. Use its tools for questions about Core Web Vitals, PageSpeed or a slow page.

- Sign in once with `/mcp auth coredash`.
- For a site that is not in CoreDash, call `check_site`. It reads Google's CrUX for any address.
- For a site in CoreDash, call `list_projects` first, then `get_fix_first` for what to fix first.
- Ask the user before `add_site`, `start_trace` or `start_lighthouse_run`.
- Name the source with every number: CoreDash (real users), CrUX or Lighthouse (lab).
