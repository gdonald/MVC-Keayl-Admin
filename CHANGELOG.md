# Changelog

All notable changes to MVC::Keayl::Admin are documented here.

## [0.9.3] - 2026-12-07

### Changed

- `keayl-admin generate admin:install` writes
  `app/admin/AdminRegistrations.rakumod`, exporting a `register-admin` sub with
  the configuration, dashboard block, and authentication stub, and adds
  `use AdminRegistrations;` and `register-admin;` to `config/application.raku`.
  It no longer writes `config/initializers/admin.raku`,
  `config/initializers/admin_authentication.raku`, or `app/admin/dashboard.raku`.
- `admin:install` adds `AdminRegistrations` to the application's `META6.json`
  `provides`. The generated application lines, tests, and specs contain no
  `use lib`.
- `keayl-admin generate admin <Model>` adds its registration to
  `register-admin` instead of writing `app/admin/<model>.raku`, and exits
  non-zero when `admin:install` has not run.

### Fixed

- The generated authentication stub passes `name` to
  `MVC::Keayl::Admin::Authentication::Basic`.
- `admin:install` adds `use MVC::Keayl::Admin;` to `config/routes.raku`, so the
  routes compile when loaded on their own.
- A request for an action the resource's `actions` leaves out, including a
  batch Destroy, answers 403.

## [0.9.2] - 2026-10-28

### Added

- A policy `defaults` method returning column values set on every created
  record, merged over the posted attributes.
- `MVC::Keayl::Admin.endpoint` accepts `controller-options`, passed to the admin
  controllers.

### Changed

- A custom batch action is authorized with its own name instead of `destroy`.
- Requires MVC::Keayl 0.9.3 or later, whose mounted dispatcher takes the host's
  `secret`.

### Fixed

- Batch actions load the selected records through the policy scope and check
  each one against the policy.
- Collection actions receive the policy-scoped relation.
- A nested resource loads its parent through the parent resource's policy scope
  and answers 404 when the parent is outside it.

## [0.9.1] - 2026-09-18

### Added

- A default index ordering, so an index with no `sort` in the query string and no
  declared `sort-order` falls back to `id` descending and lists the newest
  records first.
- A `:display` block on a has-many or has-and-belongs-to-many show attribute,
  rendering the collection as a summary string in place of the per-record link
  sub-table, HTML-escaped unless the attribute is declared `:html`.
- The American spelling `canceled` as a `status-tag` value, rendering the danger
  variant alongside the existing `cancelled`.

### Changed

- Delete and custom-action confirmations now use a Bootstrap modal in the admin
  layout instead of the browser's native `confirm` dialog, for both HTMX deletes
  and plain form submissions.

### Fixed

- Edit-form fields pre-filling from the record's current values.

## [0.9.0] - 2026-07-11

Initial public release. A generated administration interface for
[MVC::Keayl](https://github.com/gdonald/MVC-Keayl) applications. The admin
mounts as an engine, delegates the model layer to
[ORM::ActiveRecord](https://github.com/gdonald/ORM-ActiveRecord)
and view rendering to
[Template::HAML](https://github.com/gdonald/Template-HAML),
and ships a Bootstrap 5, Bootstrap Icons, and HTMX frontend served through the
asset pipeline.

### Added

- Engine mounting so the admin attaches to a host MVC::Keayl application without
  the framework depending on the admin.
- Resource registration with an explicit DSL, backed by a registry of declared
  resources.
- Index pages with columns, sorting, and pagination.
- Index presentations and panels for laying out list views.
- Show pages with attribute and panel rendering, including nested `belongs_to`
  associations.
- Forms for create and update, with fields, formatters, and validation surfacing.
- A `:label` option on `column` and `field` to override the humanized column
  header or form label.
- An `:html` flag on `column` and `attribute` so a trusted `display` value renders
  as raw markup instead of being HTML-escaped, honored on the table, grid, and
  blog index presentations and on show-page attributes.
- Filters and search, with association filters that require an explicit
  `collection` so large tables are never enumerated into a dropdown, in an
  offcanvas panel rendered outside the htmx-swapped index body so sorting,
  paging, or filtering never tears down an open panel.
- Scopes for predefined, named record subsets.
- Destroy, batch, and custom actions, with per-action availability and a toolbar
  that groups batch controls on the left with the collection actions, New-record
  button, and Filters button on the right, and a footer row placing pagination
  and the record summary opposite the export links.
- Menu bar actions and a navigable left sidebar with a dashboard landing page.
- Nested resources.
- Data export.
- Authentication, with session and HTTP basic strategies.
- Authorization, with roles, abilities, and policies.
- Layout and chrome: a Django-style left sidebar of grouped, ordered menu
  entries and a right main content area, with page headings that name the current
  page and breadcrumbs limited to a nested resource's ancestor trail.
- Asset pipeline serving vendored Bootstrap 5, Bootstrap Icons, and HTMX, with
  progressive enhancement so every action degrades to a full-page request when
  JavaScript is disabled.
- Internationalization support.
- Inflection and pluralization helpers for generated labels and routes,
  title-casing each word of a label and dropping a trailing `_id` or `_at`
  suffix.
- `keayl generate admin <Model>` generator that reads the schema and writes
  explicit declarations for the developer to edit.
- Test support helpers for exercising admin resources.
