## 0.12.1
### Added
- fixproj.toml: Added cleanup_commands.
- Added some doctests.
### Changed
- Incorporated `TEST[...]` syntax for some tests.

## 0.12.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.7.0. Depends on minilib-common@0.16.0.
- Added some doctests.

## 0.11.1
### Changed
- Added `-s` option and `CFLAGS=-Wall` option to the `make` command that builds `lib.o`.

## 0.11.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.6.0. Depends on minilib-common@0.15.0.
- Minilib.Text.SimpleParser, Minilib.Text.WParser: Changed `_NotMatch` to `e_NotMatch`.
- Reorganized imports using `fix edit explicit-import`.

## 0.10.1
### Changed
- Added indirect dependencies.

## 0.10.0
### Changed
- Merged PR#2 (thanks to tttmmmyyyy san).
  - Migrate to the unboxed-Array standard library.
  - fixproj.toml: Bumped `fix_version` to 1.5.0.
- Upgraded to minilib-common@0.14.0.

## 0.9.4
### Changed
- Upgraded to minilib-common@0.13.2.
- Modified some code to remove the deprecation warnings.
- Minilib.Text.Unicode: `UTFString::get_size` is now deprecated. Use `@size` instead.

## 0.9.3
### Fixed
- Minilib.Text.Unicode: Changed `to_iter` and `split` to return iterators of opaque types.

## 0.9.2
### Changed
- Utilized minilib-common@0.13.0.

## 0.9.1
### Fixed
- Fixed an issue where `UnicodeTest::test_get_width` failed in the CI environment.

## 0.9.0
### Breaking Changes
- Minilib.Text.SimpleParser: `Stream` now holds an array of characters instead of an iterator of characters.
- Minilib.Text.SimpleParser: Changed the first column number of `Stream` from 0 to 1.
- Minilib.Text.WParser: Changed the first column number of `WStream` from 0 to 1.
- Moved `Minilib.Text.WideChar::WideChar::get_width` to `Minilib.Text.Unicode::UTFString::get_width`.
### Added
- Minilib.Text.SimpleParser: Added `impl Parser: MonadErrorIF`.
- Minilib.Text.WParser: Added `impl WParser: MonadErrorIF`.
- Minilib.Text.Unicode: Added `UTFString::to_wide_char`.
### Changed
- Minilib.Text.SimpleParser: `error_parser`, `match_char_if_exists` is now deprecated.
- Minilib.Text.WParser: `error_parser` is now deprecated.
- Clarified in the documentation that `match_integer` matches a non-negative integer.
### Fixed
- Minilib.Text.WParser: Fixed `eval_wparser` did not work.

## 0.8.3
### Added
- Minilib.Text.Unicode: Added `from_iter`, `to_iter`, `split`.
### Changed
- Utilized minilib-common@0.12.3.
### Fixed
- Minilib.Text.Unicode: `find`: Fixed a bug where `"ababa".find("aba", 3)` caused a crash.

## 0.8.2
### Fixed
- Minilib.Text.Locale::get_locale: Changed `_unsafe_from_c_str_ptr` -> `unsafe_from_c_str_ptr_io`.

## 0.8.1
### Added
- Added Minilib.Text.WParser.
- Minilib.Text.SimpleParser: Added `eval_parser`, `eval_parser_str`.
- Minilib.Text.Unicode: Added `from_array`, `to_array`, `from_code_unit`.
### Changed
- Minilib.Text.SimpleParser: `ParseResult` is now deprecated. Changed document comments.

## 0.8.0
### Changed
- fixproj.toml: Bumped `fix_version` to 1.3.0. Depends on minilib-common@0.12.0.

## 0.7.2
### Added
- Minilib.Text.Unicode: Added `find`, `push_back`, `pop_back`, `set`.
- Minilib.Text.WideChar: Added `get_width`.
### Changed
- Minilib.Text.Locale: Changed `init_locale` implementation.
### Fixed
- Minilib.Text.SimpleParser: Fixed a bug where the first line number of `Stream` was 0.
- Minilib.Text.Unicode: Fixed that `LessThan`, `LessThanOrEq` did not work.

## 0.7.1
### Added
- Minilib.Text.Locale: Added `with_locale`, `lc_*`, `locale_*`.

## 0.7.0
### Added
- Added Minilib.Text.Locale.
- Added Minilib.Text.WideChar.

## 0.6.0
### Added
- Minilib.Text.Unicode: Added `UTF8String`, `UTF16String`, `UTF32String`.
