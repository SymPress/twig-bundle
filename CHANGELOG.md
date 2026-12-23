# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
where applicable.

## 1.3.7 — 2026-12-23

- Return an empty string when `size_format` gets a value that is not a number, and pass arguments of `action()` by position only, as `do_action()` requires.

## 1.3.6 — 2026-12-23

- Accept any text in `aria-*` attributes of inline SVGs. A label with a backslash or a CSS function name such as `url(` was removed from the file or refused in the template.

## 1.3.5 — 2026-12-23

- Require Twig 3.32.1 for its December 21 security advisories.

## 1.3.4 — 2026-12-18

- Update affected Symfony components in the lock file to 8.1.15.

## 1.3.3 - 2026-11-28

- Update the locked Symfony components to 8.1.12 for the November 25 security advisories. Update Twig to 3.31.1 for its November security advisories.

## 1.3.2 - 2026-11-23

- Cache Post models per site. On multisite, a post loaded after
  `switch_to_blog()` no longer reuses the model of the same ID from another site.
- Require Symfony DependencyInjection 8.1.11 like the other Symfony components.
- Document that the native `post.wpPost` bypasses password protection.
- CI: pin `sympress/workflows` to 1.3.2 and let Dependabot update action pins.

## 1.3.1 - 2026-11-06

- Use the Symfony 8.1.11 security patches released on November 4.

## 1.3.0 - 2026-10-25

- Add `svg()` to inline theme SVG files with child-to-parent fallback. Files
  pass an element and attribute allowlist before crossing the Html boundary;
  references stay local, entity declarations are refused and unnamed icons are
  hidden from assistive technology. Requires `ext-dom`.
- Scope test autoloading to `tests/Unit` and `tests/Fixtures` so the optimized
  classmap no longer follows the WordPress fixture's path-repository symlink.

## 1.2.3 - 2026-10-16

- Require Symfony HttpFoundation 8.1.9 or newer to exclude CVE-2026-108082
  and include the follow-up fix for whitespace header separators.
- Require patched SymPress Kernel and Framework Bundle releases so lowest
  dependency resolution also excludes vulnerable ExpressionLanguage and YAML.
- Require a patched Symfony YAML version in the WordPress integration fixture
  to exclude CVE-2026-109413.
- Cover Cache-Control parsing with long whitespace runs and whitespace separators.

## 1.2.2 - 2026-10-03

- Run the complete dependency canary and QA checks of the pinned SymPress
  workflows. No runtime changes.

## 1.2.1 - 2026-10-02

- Require the stable SymPress release train (Framework Bundle 1.0.2, Kernel
  1.1.1) and keep tests, CI and local configuration out of Composer archives.
- Pin reusable workflows to a reviewed commit, add a weekly dependency canary
  and run the native WordPress fixture in a dedicated DDEV job.

## 1.2.0 - 2026-10-01

- Make WordPress helpers and the shared document layout available to registered
  themes in admin requests and during early MU-plugin rendering. Keep frontend
  theme paths and template interception isolated from regular admin requests.
- Preserve the main query during secondary post loops, and reset captured
  template candidates before WordPress begins frontend template resolution.
- Add public-only User profiles, lazy Post author/taxonomy accessors, and
  container-injected dependencies for readonly post and term models.
- Collect menu objects through the native WordPress menu pipeline, including
  full filter arguments, item-title filters, descriptions and title attributes.
- Support DateInterval formatting through Twig and retain object timezones when
  date/wp_date receives timezone: false.
- Limit debug comments to renderCurrent(); explicit renders and blocks stay clean.
- Clarify composer candidate matching and the trust boundary of action().
- Test these behaviors with compiled containers and real WordPress, including
  early bootstrap, admin rendering, nested queries and native menu filters.

## 1.1.2 - 2026-10-01

- Withdraw custom WordPress escape strategies that double-escaped entities under
  Twig HTML autoescaping. Use `value|esc_url` and the other WordPress filters
  instead of `value|e('esc_url')`; standard Twig strategies remain unchanged.
- Accept null text/HTML input as an empty string and return empty output for null
  `time_ago`/`size_format` values, avoiding errors for missing metadata/ACF fields.
- Test URL entity preservation and nullable filters with Twig 3.30 and real WordPress.

## 1.1.1 - 2026-10-01

- Escape untrusted `wpautop` input before paragraph formatting and sanitize
  shortcode output with `wp_kses_post()`. Scripts, event handlers and unsafe URL
  protocols are no longer exposed as safe HTML; shortcode scripts must be enqueued.
- Restrict PHPStan paths to source, unit tests and fixtures so an installed
  WordPress integration fixture cannot recurse through its self-referencing symlink.
- Add `wp_date` as an explicit WordPress date filter, retaining the `date` alias.
- Cover these HTML boundaries with Twig rendering tests and real WordPress checks.
- Limit coding-standard exceptions to the specific files that require them.

## 1.1.0 - 2026-10-01

- Add an opt-in WordPress theme layer with active-slug selection, child-first
  `@theme` paths, native hierarchy capture, PHP/plugin precedence, custom templates,
  block rendering and a shared document layout.
- Add lazy posts, post/term model attributes, loop restoration, query context,
  template composers, menu/pagination objects and optional ACF metadata conversion.
- Add lazy WordPress Twig runtimes, WordPress date formatting, explicit escaping
  strategies and a reusable lint rule rejecting the `raw` filter in themes.

- Register custom page templates in admin requests as well as the frontend.
- Preserve composer attribute patterns and priorities when interface autoconfiguration also adds a tag.

## 1.0.x

- Symfony TwigBundle integration, SymPress renderer services and global-provider support.
