# MergeGuard

A self-hosted GitHub App for policy-driven pull request automation, created by [Marcus Vinicius Tavares](https://github.com/mvtavares).

MergeGuard evaluates repository YAML policies against changed files, PR size, authors, labels, and dependency versions. It publishes GitHub checks, enforces contextual approval requirements, and supports PR dependencies and automatic approvals or merges.

**The hosted service and SaaS dashboard are retired.** The standalone app runs with your own GitHub App credentials and webhook server. No dashboard, database, Supabase, Stripe, or PostHog account is needed.

- [Source code and self-hosting instructions](https://github.com/MergeGuard/mergeguard-app)
- [Documentation](https://docs.mergeguard.dev)
- [Engineering case study and lessons learned](https://docs.mergeguard.dev/case-study)
- [Issues and feature requests](https://github.com/MergeGuard/mergeguard-app/issues)

The core is licensed under [Apache 2.0](https://github.com/MergeGuard/mergeguard-app/blob/main/LICENSE). The former dashboard is preserved separately as historical source.
