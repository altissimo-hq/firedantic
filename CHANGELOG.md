# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.23.1] - 2026-12-31

### Fixed

- Widened `OrderDirection` to `str` so `order_by` and `IndexField` type-check cleanly
  with `google-cloud-firestore >= 2.34`, which types `Query.ASCENDING` and
  `Query.DESCENDING` as `str`. (#65)

## [0.23.0] - 2026-10-26

### Removed

- Python 3.10 support. Python 3.10 reached end of life in October 2026, and the fix for
  vulnerabilities in `filelock`, a development dependency, needs Python 3.11 or later.
  pip on Python 3.10 keeps installing 0.22.4. Upstream `firedantic` on PyPI still
  supports Python 3.10.

### Security

- Updated development dependencies in `poetry.lock` with known vulnerabilities:
  `certifi` 2026.10.23 (GHSA-6q48-6c7w-9gw2), `virtualenv` 21.14.13 and `filelock`
  4.2.4.

## [0.22.4] - 2026-09-28

### Added

- Added `require_document_id()` to models, which returns the document ID as a `str`, or
  raises `ModelNotFoundError` if the model hasn't been saved. The ID field is
  `Optional`, so this saves an `assert` wherever a saved or loaded model's ID is passed
  on as a `str`.

## [0.22.3] - 2026-09-28

### Fixed

- `SecretStr`, `SecretBytes` and `Secret[...]` fields are stored as their value. Since
  0.20.0 they were stored as pydantic's masked placeholder `"**********"` (or
  `b"**********"`), so the secret was lost, and filters on them compared against the
  placeholder. Documents saved with 0.20.0 to 0.22.2 hold the placeholder, which can't
  be turned back into the secret. To find them, query the secret field for
  `"**********"`, and save the real values again. Before 0.20.0 these fields failed to
  save.

## [0.22.2] - 2026-09-28

### Changed

- This fork is published on PyPI as `altissimo-firedantic`. The import name stays
  `firedantic`. Don't install it alongside upstream `firedantic`, since both install the
  same package.

## [0.22.1] - 2026-09-28

### Fixed

- `model_for()` on sub-models and subcollections has type annotations, so it returns the
  sub-model's class (e.g. `type[Talk]`) instead of `Any`, and strict type checkers no
  longer report it as an untyped call.
- The model settings `__collection__`, `__document_id__`, `__db_config__`,
  `__ttl_field__`, `__composite_indexes__`, `__field_indexes__`, `__collection_group__`,
  `__discriminator__` and `__collection_cls__` are declared as `ClassVar`, so type
  checkers no longer treat them as model fields. Before, a typed sub-model class
  required `__document_id__` and `__collection_cls__` arguments.

## [0.22.0] - 2026-09-27

### Added

- Added `get_full_ordering()` to models, which returns the complete ordering of a
  `find()` query: the given orderings, then unordered inequality fields by name, then
  `__name__`, including inequality filters inside `op.OR` and `op.AND`. Paginators need
  it to build cursors.

### Fixed

- `find()` and `find_in_group()` with an explicit `__name__` ordering and an inequality
  filter on a field that isn't ordered work. Firestore adds that field after `__name__`
  and rejects the query, so firedantic orders it before `__name__`.
- `limit_to_last` and collection group paging with an inequality filter on `__name__` no
  longer order by `__name__` twice, which Firestore rejects.

## [0.21.1] - 2026-09-27

### Fixed

- The package declares `__all__`, so type checkers that don't allow implicit re-exports,
  like mypy with `--strict`, accept `from firedantic import Model` and the other
  documented imports. `firedantic.exceptions` declares it too, so importing firedantic
  no longer also exposes the `typing` names and `FailedPrecondition` that module
  imports.

## [0.21.0] - 2026-09-27

### Added

- Added optimistic concurrency: `update()` and `delete()` take `if_unchanged=True` to
  write only if the stored document hasn't changed since the model was loaded or
  written, and raise `DocumentChangedError` if it has. Models track the document's
  update time, which `get_update_time()` returns.
- Added `stream()` and `stream_in_group()`, which yield the models of `find()` and
  `find_in_group()` one at a time instead of loading them all into a list. They take the
  same arguments, except `limit_to_last`.
- Added `start_at`, `end_before`, `end_at` and `limit_to_last` to `find()` and
  `find_in_group()`, for paging backwards and ranges between cursors. `limit_to_last`
  with `end_before` returns the page before a cursor.
- Added `aggregate()` and `aggregate_in_group()`, which return the count and the sums
  and averages of several fields from one aggregation query, as `Aggregates`. Firestore
  only includes the documents that have every aggregated field.

## [0.20.0] - 2026-09-27

### Added

- Added `to_firestore_value()`, which converts a value to one Firestore can store the
  way firedantic stores model data and filter values.

### Fixed

- Models with fields of types Firestore can't store, like `HttpUrl`, `date`, `Decimal`,
  `Enum`, `UUID` or `timedelta`, can be saved, updated and filtered on. Enums are stored
  as their value, timedeltas as total seconds and other types as pydantic's JSON form,
  e.g. dates as ISO strings and decimals as exact strings. They read back into the
  model. Writes of these types failed before, so no stored data changes.

## [0.19.0] - 2026-09-27

### Added

- Added `firedantic export-indexes` (also `python -m firedantic export-indexes`), which
  exports the indexes and TTL policies declared in models to `firestore.indexes.json`.
  `--update` adds them to an existing file and `--check` fails if the file is missing
  any, for CI. `export_firestore_indexes()` and `merge_firestore_indexes()` do the same
  from Python.
- Added `__field_indexes__` and `collection_group_field_index()` for declaring the
  single-field indexes with collection group scope that collection group queries need.
  `set_up_field_indexes()` creates them as field overrides that keep the field's current
  indexes, and `set_up_composite_indexes_and_ttl_policies()` now creates them too.
  `MissingIndexError` shows the declaration for missing single-field indexes.
- Added `MissingIndexError`, raised when Firestore rejects a query because an index is
  missing. Its message shows the index as a firedantic declaration and as a
  `firestore.indexes.json` entry, decoded from the console link in Firestore's error.
- Added a `recursive` option to `delete()`, which also deletes the documents in all
  subcollections below the model's document and returns the number of deleted documents.
  Firestore doesn't delete subcollections with their parent, so without it they are left
  behind and still found by collection group queries. It's not atomic and raises
  `ValueError` in a transaction or batch.

### Changed

- The index and TTL setup functions take the database from each model's configuration
  when `database` isn't given, instead of always using `(default)`. The field index
  setup takes the project from it too.

### Fixed

- TTL policy setup only updates the field's TTL config, so it can't undo a change to the
  field's indexes.

## [0.18.0] - 2026-09-27

### Added

- Added batched writes: `save()`, `create()`, `update()`, `increment()` and `delete()`
  take a `batch`, from the new `get_batch()` and `get_async_batch()` helpers, to add the
  write to a Firestore write batch that is committed all at once.
- Added a `start_after` cursor to `find()` for paging through results, like the one in
  `find_in_group()`. It takes a model from the previous page, its document ID or path,
  or a document snapshot.
- Added OR filters: `op.OR` (`"$or"`) and `op.AND` (`"$and"`) take a list of filter
  dicts and can be nested, e.g.
  `find({op.OR: [{"stock": 0}, {"price": {op.GTE: 10}}]})`. They work in every method
  that takes a filter.
- Added `sum()` and `avg()` to models, which sum and average a numeric field of the
  matching documents with an aggregation query, and `sum_in_group()` and
  `avg_in_group()` for the model's collection group. The average is `None` if no
  matching document has the field.

## [0.17.0] - 2026-09-27

### Added

- Added a `merge` option to `save()`, which writes only the saved fields and keeps the
  other fields of the stored document. With `exclude_unset=True` it saves only the
  fields that were set.
- Added `create()` to models, which saves the model as a new document and fails with
  `AlreadyExists` if the document already exists.
- Added `update()` to models, which updates fields of the stored document and fails with
  `NotFound` if the document doesn't exist. It takes model field names, whose current
  values it writes, or a dict of Firestore field paths and values like Firestore's
  `update()`, which it validates and applies to the model instance.

## [0.16.0] - 2026-09-27

### Added

- Added `count()` to models, which counts matching documents with a count aggregation
  query. Based on upstream ioxiocom/firedantic#95.
- Added `get_by_doc_ids()` to models and `get_by_ids()` to `Model` and `SubModel`, which
  fetch several documents in one request, in the order of the given IDs. Based on
  upstream ioxiocom/firedantic#95.
- Added `increment()` to models, which atomically increments a numeric field and applies
  the same change to the model instance. It accepts nested field paths and aliases.
  Based on upstream ioxiocom/firedantic#95.
- Added `count_in_group()` to models, which counts matching documents in the model's
  collection group with a count aggregation query. Unlike `find_in_group()`, it can't
  skip documents whose path doesn't match the collection template.
- Added a `py.typed` marker so type checkers use firedantic's type hints (PEP 561).

### Fixed

- The `filter_` argument of `find()`, `find_one()`, `find_in_group()` and
  `find_one_in_group()` is now typed `Dict[str, Any]`, so filters on `int`, `float`,
  `bool`, `None` or `datetime` values no longer fail type checking. Based on upstream
  ioxiocom/firedantic#88.
- `SubModel.get_by_id()` is typed to return the sub-model class instead of `BareModel`.

## [0.15.0] - 2026-09-27

### Changed

- `truncate_collection()` and `delete_all()` delete documents with batched writes
  instead of one request per document.
- `delete_all(config_name=...)` now uses the given configuration; it was ignored.
- `delete(transaction=...)` no longer tries to rebuild the document reference from the
  transaction's client. Like `save()`, the transaction must come from the model's
  client.
- Lazily created async clients are recreated when used from a different event loop than
  the one they were created on, e.g. across `asyncio.run()` calls. Clients passed to
  `configuration.add()` are never replaced.
- `configuration.get_collection_name()`, `get_collection_ref()` and
  `get_async_collection_ref()` follow the same rules as the model methods: they use the
  model's `__db_config__` by default, create clients lazily, and raise
  `CollectionNotDefined` instead of deriving a name from the class name.
- Pinned the GitHub Actions in both workflows to current releases.

### Fixed

- `save()` no longer writes the document ID into the document when the ID field has an
  alias.
- `set_up_composite_indexes` no longer treats an index of a collection group with a
  longer name (e.g. `surveys_archive`) as an existing index of `surveys`.

## [0.14.0] - 2026-09-27

### Added

- Added collection group queries with `find_in_group()` and `find_one_in_group()`,
  including cursor pagination with `start_after`.
- Added `__discriminator__` to filter collection group queries by a field's default
  value, and `__collection_group__` to override the collection group ID.
- Added `get_document_path()` to models and `get_parent_id()` to sub-models.

### Fixed

- Fixed `set_up_composite_indexes` using the whole collection path instead of the
  collection group ID for sub-models.
- Fixed `set_up_ttl_policies` raising `CollectionNotDefined` for sub-models; it now uses
  the collection group ID like composite indexes do.
- `model_for()` now validates the values substituted into `__collection_tpl__` and
  raises `InvalidDocumentID` if one is `None` or not a valid document ID, e.g. contains
  a `/`, which would have pointed the model at a different document's subcollection.

## [0.13.2] - 2026-05-06

### Fixed

- Fixed multi-database routing bugs where the `database` parameter was ignored during
  client initialization.
- Fixed an issue where dynamic sub-models created via `model_for()` would lose their
  `__db_config__` attribute, causing them to revert to the default database.
- Fixed sub-collection routing to correctly use the model's configured database.
  Sub-models always use their parent model's `__db_config__`, since a subcollection
  lives under its parent document.

## [0.13.1] - 2026-02-14

### Changed

- Migrated development tooling from black/isort/flake8 to ruff for linting and
  formatting
- Updated pre-commit hooks to use ruff
- No functional changes to library behavior

## [0.13.0] - 2025-12-12

### Added

- Added support for multiple firestore clients.

## [0.12.0] - 2025-11-20

### Changed

- Update underlying libraries to resolve possible security issues.

### Removed

- Removed support of Python 3.9.

## [0.11.0] - 2025-06-06

### Added

- Support for transactions, a big thanks to `@lukwam` for this! For more details of how
  to use this, see the new section in the README.

## [0.10.0] - 2025-02-26

### Added

- Added support for Python 3.13.

### Changed

- Updated underlying libraries, such as pydantic, grpcio and google-cloud-firestore, as
  well as dev dependencies.
- Updates to pre-commit hooks.

### Removed

- Removed support for Python 3.8, it was end of life on 2024-10-07.
- Removed the `remove_prefix` from `firedantic.utils` (needed only for Python 3.8).

## [0.9.0] - 2025-02-21

### Added

- Added support for `exclude_none` and `exclude_unset` in `save` method.

### Fixed

- Switched Firestore `query.where()` to use the 'filter' keyword argument instead of
  positional arguments. This eliminates a UserWarning that was introduced in
  `google-cloud-firestore` 2.11.0.
- Internal, for builds only: Locked poetry in GitHub workflows to version 1.8.5, as
  version 2.0.0 and later create METADATA files with version 2.3 instead of 2.2 and the
  action to publish the package failed with an error about supported metadata versions
  being 1.0, 1.1, 1.2, 2.0, 2.1, 2.2.

## [0.8.1] - 2024-12-09

### Changed

- Improve type hints for `find` and `find_one` methods.

## [0.8.0] - 2024-10-16

### Added

- New `reload` method to refresh model state from the database.

## [0.7.2] - 2024-06-17

### Fixed

- Ensure TTL policies are created by `async_set_up_composite_indexes_and_ttl_policies`
  and `set_up_composite_indexes_and_ttl_policies` also when passing in the models as a
  generator, for example when using `get_all_subclasses()`.

## [0.7.1] - 2024-06-14

### Fixed

- Don't raise an `AttributeError` when setting up indexes for models if there's a model
  without any indexes (i.e. a model does not at all define the `__composite_indexes__`).
- Fix bug that the configured prefix was not used when creating indexes. Please note
  that if you have been using indexes and a collection name prefix, the indexes created
  before this fix will be for the wrong collection names (i.e. missing the prefix)! Thus
  please go through your indexes and remove the accidentally created ones after updating
  to this version.

## [0.7.0] - 2024-03-27

### Added

- Support for composite indexes via `__composite_indexes__` property in model classes.

## [0.6.0] - 2024-02-26

### Added

- Add support for order_by, limit and offset in find queries

## [0.5.1] - 2024-02-12

### Changed

- Fix pytest warnings in console output
- Update CI pipeline to use trusted PyPI publisher instead of a token
- Add make-changelog invoke command

## [0.5.0] - 2023-10-09

### Changed

- Update pydantic from version 1.x to version 2.x

## [0.4.0] - 2023-10-03

### Added

- Support for TTL policies and specifying a `__ttl_field__` in the model classes.

### Removed

- Remove support for Python 3.7, which is EOL, require 3.8.1 or newer.

### Changed

- Switch tests to use new firestore emulator, improve documentation about running it.
- Update authors (company was renamed to IOXIO Ltd).

## [0.3.0] - 2022-08-04

### Changed

- Update dependencies.
- Switch from Travis CI to GitHub actions.
- Update pre-commit hooks.
- Update links to GitHub repo due to organization rename.
- Switch to poetry-core.

### Added

- Add pre-commit hook and configs for prettier.

## [0.2.8] - 2021-10-26

### Fixed

- Validate special characters in document ID and ensure `get_by_id`/`get_by_doc_id`
  raises `ModelNotFoundError` in case of such issues. Especially an uneven number of
  slashes could raise a ValueError. Saving a model can now raise an `InvalidDocumentID`
  exception in case the ID is invalid.

## [0.2.7] - 2021-10-25

### Fixed

- `get_by_id`/`get_by_doc_id` with an empty string raises a `ModelNotFoundError` instead
  of leaking a `google.api_core.exceptions.InvalidArgument` exception.

## [0.2.6] - 2021-09-20

### Added

- Support for subcollections

### Fixed

- Fixing support for `_` prefixed document ID attributes

## [0.2.5] - 2021-08-20

### Added

- Support for customizing the field used to hold the document ID. By subclassing the
  `AsyncBareModel`/`BareModel` it's possible to use any field for the document ID, not
  just the `id`, which is used by `AsyncModel`/`Model`.

### Changed

- Update `grpcio` to `^1.39.0` which fixes a problem with emulator support on Windows.
- Pre-commit hooks for keeping line-endings consistent.

### Fixed

- Incorrect links in CHANGELOG.md

## [0.2.4] - 2021-05-24

### Fixed

- Allow firedantic to be used with older versions of `google-cloud-firestore` that works
  with the firestore emulator on Windows.

## [0.2.3] - 2021-05-21

### Added

- `firedantic.operators` with operators as constants to avoid gotchas with filters like
  `not-in` and `array_contains`. Preferable way to build queries is to
  `import firedantic.operators as op` and then use `op.NOT_IN`, `op.ARRAY_CONTAINS`,
  `op.GTE` and so on.

### Fixed

- Fix filter bug affecting `array_contains` and `array_contains_any`
- Update `pydantic` to ^1.8.2 that fixes CVE-2021-29510

## [0.2.2] - 2021-04-29

### Added

- Helpers for truncating collections

### Changed

- Make the filter optional for `find` and `find_one`

## [0.2.1] - 2021-03-31

### Changed

- Update `google-cloud-firestore` to 2.1.0 that supports async with firestore emulator.
  Using an officially released version of `google-cloud-firestore` from PyPI will also
  make it possible to get this release of `firedantic` uploaded to PyPI.

## [0.2.0] - 2021-03-29

### Added

- New AsyncModel that supports async and await syntax.

### Changed

- Refactor file structure; `models.py` no longer exists, so make sure to import `Model`
  directly from firedantic: `from firedantic import Model`
- Update `google-cloud-firestore`. The 2.0.2 version has an
  [issue with running in async mode against the emulator](https://github.com/googleapis/python-firestore/issues/286),
  that has been fixed in the git `master`, but not included in any official release yet.
  Using the latest master (pinned to the commit hash). In case you are using poetry to
  install `firedantic`, please be aware that poetry has an
  [issue with updating from a pypi package to a git commit](https://github.com/python-poetry/poetry/issues/3803).
  The simplest work-around is to after updating `firedantic` (and thus also
  `google-cloud-firestore`) delete the virtualenv and then run `poetry install` again
- Update `pydantic` to 1.8.1 and `grpcio` to 1.36.1
- Fixes for Mypy errors and warnings
- Updated examples in README

## [0.1.4] - 2020-12-08

### Added

- `Model.find` to do more complex queries supporting all Firestore operators

## [0.1.3] - 2020-11-09

### Changed

- Respect model's aliases when saving a model

### Added

- `CollectionNotDefined` error
- `truncate_collection` class method for `Model`

## [0.1.2] - 2020-09-21

### Changed

- Update README.md
- Add imports to root level init
- Update CHANGELOG.md
- Bump version

## [0.1.1] - 2020-09-21

### Removed

- .nvmrc
- .prettierrc.yaml

### Updated

- README.md with build status badge
- Only run deploy to PyPi on Python 3.6 environment
- CHANGELOG.md
- Bump version

## [0.1.0] - 2020-09-21

### Added

- Project files
- CHANGELOG.md

## Changed

- Update README.md
- Update .gitignore

[unreleased]: https://github.com/altissimo-hq/firedantic/compare/0.23.1...HEAD
[0.23.1]: https://github.com/altissimo-hq/firedantic/compare/0.23.0...0.23.1
[0.23.0]: https://github.com/altissimo-hq/firedantic/compare/0.22.4...0.23.0
[0.22.4]: https://github.com/altissimo-hq/firedantic/compare/0.22.3...0.22.4
[0.22.3]: https://github.com/altissimo-hq/firedantic/compare/0.22.2...0.22.3
[0.22.2]: https://github.com/altissimo-hq/firedantic/compare/0.22.1...0.22.2
[0.22.1]: https://github.com/altissimo-hq/firedantic/compare/0.22.0...0.22.1
[0.22.0]: https://github.com/altissimo-hq/firedantic/compare/0.21.1...0.22.0
[0.21.1]: https://github.com/altissimo-hq/firedantic/compare/0.21.0...0.21.1
[0.21.0]: https://github.com/altissimo-hq/firedantic/compare/0.20.0...0.21.0
[0.20.0]: https://github.com/altissimo-hq/firedantic/compare/0.19.0...0.20.0
[0.19.0]: https://github.com/altissimo-hq/firedantic/compare/0.18.0...0.19.0
[0.18.0]: https://github.com/altissimo-hq/firedantic/compare/0.17.0...0.18.0
[0.17.0]: https://github.com/altissimo-hq/firedantic/compare/0.16.0...0.17.0
[0.16.0]: https://github.com/altissimo-hq/firedantic/compare/0.15.0...0.16.0
[0.15.0]: https://github.com/altissimo-hq/firedantic/compare/0.14.0...0.15.0
[0.14.0]: https://github.com/altissimo-hq/firedantic/compare/0.13.2...0.14.0
[0.13.2]: https://github.com/ioxiocom/firedantic/compare/0.13.1...0.13.2
[0.13.1]: https://github.com/ioxiocom/firedantic/compare/0.13.0...0.13.1
[0.13.0]: https://github.com/ioxiocom/firedantic/compare/0.12.0...0.13.0
[0.12.0]: https://github.com/ioxiocom/firedantic/compare/0.11.0...0.12.0
[0.11.0]: https://github.com/ioxiocom/firedantic/compare/0.10.0...0.11.0
[0.10.0]: https://github.com/ioxiocom/firedantic/compare/0.9.0...0.10.0
[0.9.0]: https://github.com/ioxiocom/firedantic/compare/0.8.1...0.9.0
[0.8.1]: https://github.com/ioxiocom/firedantic/compare/0.8.0...0.8.1
[0.8.0]: https://github.com/ioxiocom/firedantic/compare/0.7.2...0.8.0
[0.7.2]: https://github.com/ioxiocom/firedantic/compare/0.7.1...0.7.2
[0.7.1]: https://github.com/ioxiocom/firedantic/compare/0.7.0...0.7.1
[0.7.0]: https://github.com/ioxiocom/firedantic/compare/0.6.0...0.7.0
[0.6.0]: https://github.com/ioxiocom/firedantic/compare/0.5.1...0.6.0
[0.5.1]: https://github.com/ioxiocom/firedantic/compare/0.5.0...0.5.1
[0.5.0]: https://github.com/ioxiocom/firedantic/compare/0.4.0...0.5.0
[0.4.0]: https://github.com/ioxiocom/firedantic/compare/0.3.0...0.4.0
[0.3.0]: https://github.com/ioxiocom/firedantic/compare/0.2.8...0.3.0
[0.2.8]: https://github.com/ioxiocom/firedantic/compare/0.2.7...0.2.8
[0.2.7]: https://github.com/ioxiocom/firedantic/compare/0.2.6...0.2.7
[0.2.6]: https://github.com/ioxiocom/firedantic/compare/0.2.5...0.2.6
[0.2.5]: https://github.com/ioxiocom/firedantic/compare/0.2.4...0.2.5
[0.2.4]: https://github.com/ioxiocom/firedantic/compare/0.2.3...0.2.4
[0.2.3]: https://github.com/ioxiocom/firedantic/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/ioxiocom/firedantic/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/ioxiocom/firedantic/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/ioxiocom/firedantic/compare/0.1.4...0.2.0
[0.1.4]: https://github.com/ioxiocom/firedantic/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/ioxiocom/firedantic/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/ioxiocom/firedantic/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/ioxiocom/firedantic/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/ioxiocom/firedantic/releases/tag/0.1.0
