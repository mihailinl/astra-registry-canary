# release-canary-b435262

A test fixture, not a plugin for users. It is BOT-88's canary caller for
AstraPlugins' `plugin-release.yml` at
`b43526241b57e9ee0fda27933662f7cba2285209` (merge of #271: the plan filters
the native legs by plugin.toml's `[platform].os`, 2026-12-19), the commit that
trust.json serial 7 allowlists. Because trust.json allowlists the commit,
`canary-tag.yml`'s weekly job tags and releases it like any other allowlisted
commit. See the repository's README.

It is a copy of release-canary-468a973 (the scaffold `astra-plugin new
--template tool` writes, CLI 0.5.2), renamed: one tool that says hello. It
declares no `[platform].os`, so it still builds all three native legs.
