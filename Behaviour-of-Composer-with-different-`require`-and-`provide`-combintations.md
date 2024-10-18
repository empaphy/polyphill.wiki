Since this is not explicitly documented in depth anywhere, I decided to test the behaviour of `composer update` when using
all possible combinations of the packages `ext-uuid` and `symfony/polyfill-uuid` across the `require` and `provide` lists in `composer.json`.

## Observations made when combining `require`, `provide`.

The phrases **install** and **remove** refers to whether packages are added list of `packages` in the `composer.lock`,
and are subsequently installed. The phrase **error** implies that composer is unable to continue operating.

**require `ext-uuid`**
- On systems _with_ the `ext-uuid` extension installed, nothing is done.
- On systems _without_ the `ext-uuid` extension installed, an **error** will be shown.

**require `ext-uuid`,<br/>
provide `ext-uuid`**
- Nothing is done.

**require `ext-uuid`,<br/>
provide `symfony/polyfill-uuid`**
- On systems that have the `ext-uuid` extension installed, **removes** the `symfony/polyfill-uuid`, because it is
  considered provided.
- On systems that do not have `ext-uuid` extension installed, an **error** will be shown.

**require `ext-uuid`,<br/>
provide `ext-uuid`, `symfony/polyfill-uuid`**
- The `symfony/polyfill-uuid` package will not be installed.

**require `symfony/polyfill-uuid`**
- The `symfony/polyfill-uuid` package is always installed.

**require `symfony/polyfill-uuid`,<br/>
provide `symfony/polyfill-uuid`**
- **Removes** the `symfony/polyfill-uuid` package.

**require `symfony/polyfill-uuid`,<br/>
provide `ext-uuid`**
- **Installs** the `symfony/polyfill-uuid` package.

**require `symfony/polyfill-uuid`,<br/>
provide `symfony/polyfill-uuid`, `ext-uuid`**
- **Removes** the `symfony/polyfill-uuid` package.

**require `ext-uuid`, `symfony/polyfill-uuid`**
- **Installs** the `symfony/polyfill-uuid` package.

**require `ext-uuid`, `symfony/polyfill-uuid`,<br/>
provide `ext-uuid`**
- **Installs** the `symfony/polyfill-uuid` package.

**require `ext-uuid`, `symfony/polyfill-uuid`,<br/>
provide `symfony/polyfill-uuid`**
- **Installs** the `symfony/polyfill-uuid` package.

**require `ext-uuid`, `symfony/polyfill-uuid`,<br/>
provide `ext-uuid`, `symfony/polyfill-uuid`**
- **Removes** the `symfony/polyfill-uuid` package.

## Conclusions

- Package `symfony/polyfill-uuid` will be installed as long as all the below are true
  - `symfony/polyfill-uuid` is **required**
  - any packages **provided** by `symfony/polyfill-uuid` (such as `ext-uuid`) are **required** elsewhere
  - any packages **provided** by `symfony/polyfill-uuid` (such as `ext-uuid`) are not **provided** elsewhere
