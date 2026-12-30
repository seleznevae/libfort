## v0.5.3

### Bug fixes

- Count emoji and pictographs with East Asian Width `W` (Unicode 15.0) as two columns wide when calculating width of utf8 strings, so tables with emoji are aligned correctly (#77).
- Fix `ft_erase_range` using current row index instead of current column index when `FT_CUR_COLUMN` is passed as column argument.
- Fix `ft_set_cell_span` ignoring `FT_CUR_COLUMN` passed as column argument (it was not replaced with current column index).
- Fix crash in `ft_erase_range` when the range of rows lies below the last row of the table or the table is empty.
- Replace tabs in cell content with spaces, so that columns stay aligned. Previously, converting a table with tabs in wide character cells to a string failed (#73).

### Improvements

- Reduce memory usage of empty cells: a 1 KiB buffer is no longer reserved for each of them (#80).

### Internal

- Add `check_version.py` script and CI step to check that version in headers, CMake files, `ChangeLog.md` and release tag is consistent. CI is also run on release tags now.
- Add `CMake lint` CI job with `cmakelint` check of all CMake files (it was lost when CI moved from Travis to GitHub Actions).

## v0.5.2

### Bug fixes

- Preserve stream formatting state (e.g. `std::hex`, `std::setprecision`, `std::setfill`) when C++ tables are copied or moved (#75).
- Fix possible memory leak in C++ table copy constructor and copy assignment operator when an exception is thrown.
- Fix include and library paths in pkg-config file `libfort.pc` when absolute `CMAKE_INSTALL_INCLUDEDIR` or `CMAKE_INSTALL_LIBDIR` is used (e.g. in Nix packages) (#76).

### Internal

- Update Doxygen configuration for Doxygen 1.9.8 and switch documentation to [doxygen-awesome-css](https://github.com/jothepro/doxygen-awesome-css) theme.

## v0.5.1

### Bug fixes

- Fix building libfort as a shared library (DLL) on Windows: export of symbols and import library generation (#66).
  When libfort is used as a DLL without CMake, define `FT_SHARED` (and `FT_BUILDING_LIBRARY` when building the DLL itself).
- Fix installation path of pkg-config file `libfort.pc` and include directory in it when non-default `CMAKE_INSTALL_LIBDIR` or `CMAKE_INSTALL_INCLUDEDIR` is used (e.g. `lib64`).
- Fix conflict of `headers` target with targets of the parent project when libfort is added via `add_subdirectory` (the target is renamed to `libfort_headers`).

### Internal

- Add integration tests (install, `find_package`, `add_subdirectory`) on Windows and macOS to CI.
- Add builds of shared library with MSVC to CI.
- Add code coverage reports to Codecov.
- Publish documentation to GitHub Pages via GitHub Actions.

## v0.5.0

### API

- Add function `ft_col_count()` to get number of columns in the table.

### Bug fixes

- Fix `ft_printf_ln` when it is used for position which have empty cells before it.
- Fix invalid `enum ft_color` values.
- Fix configuration with CMake 4.x (minimum required CMake version is 3.10 now).

### Internal

- Migrate CI from Travis CI, AppVeyor, Cirrus CI and Drone to GitHub Actions.
- Add builds with gcc 9-14, clang 14-20, MSVC 2022, MinGW, AppleClang, tcc, FreeBSD 14, Alpine (musl), arm64 and armv7 to CI.
- Enable sanitizer builds with AppleClang.
- Fix compilation of tests with new clang and MinGW.
- Fix amalgamate.py for Python 3.
- Add spell checking with codespell and fix typos.

## v0.4.2

### Internal

- Add builds with gcc-9 to CI.
- Fix invalid pointer to integer cast that might cause problems on some platforms.
- Fix spelling in the documentation strings.

## v0.4.1

### Bug fixes

- Fix incorrect behaviour in case of using standard iostream manipulators with fort::table.

### Internal

- Add alias `libfort::fort` for `fort` target that can be used via `add_subdirectory` in cmake.

## v0.4.0

### API

- Add function `ft_erase_range` to erase range of the cells.
- Add functions to check if table is empty to the API.
- `ft_ln` returns status of operation.
- Add new table property `adding_strategy` (2 strategies available - replace(default) and insert).
- Add function `ft_row_count` (`row_count` in C++ API) to get number of rows in the table.
- Add function `ft_strerror` to get string descriptions of error codes.
- Change error code names and values.

### Bug fixes

- Fix incorrect cell width evaluation in case of invisible symbols

### Internal

- Refactoring of code that uses vectors.
- Add target export in cmake.
- Add option `FORT_ENABLE_TESTING` to turn on/off building tests and examples.
- Add option `POSITION_INDEPENDENT_CODE` for library target (libfort::fort).

### Docs

- Add tutorial from github wiki to repository.

## v0.3.2

### Bug fixes

- Fix undefined behavior due to incorrect usage of `isprint` function.
- Fix incorrect border character in `SOLID` style

### Internal

- Fix compilation for compilers other than gcc, clang, msvc.
- Add build with tcc to CI.
- Rewrote `mk_wcwidth` function.

## v0.3.1

### Bug fixes

- Fix incorrect behaviour when setting properties with `FT_CUR_...` macros.

## v0.3.0

### API

- Changes in C++ API (introduced classes `char_table` and `utf8-table` instead of `table`).
- Add function `ft_set_u8strwid_func` to set custom function to compute width of utf8 strings.

### Internal

- Refactoring of examples.

## v0.2.2

### Bug fixes

- Fix incorrect behaviour in case of wide east asian symbols.

## v0.2.1

### Bug fixes

- Fix incorrect `ft_u8nwrite` implementation.

## v0.2.0

### API

- Added support for UTF-8 strings (`ft_u8write`, `ft_u8printf` ...).
- Added getters for current cell (`cur_col`, `cur_row`, `cur_cell`) to C++ API.
- Enabled wide character and UTF-8 support by default.

### Internal

- Code refactoring.

## v0.1.6

### Internal

- Removed blank lines from `PLAIN_STYLE` and `SIMPLE_STYLE`.

### Bug fixes

- Changed specific style reset tags to universal reset style tag.
- Fix incorrect border style for the last line in the table.

### Tests

- Added more tests for border styles.

## v0.1.5

### Tests

- Add tests for 'mk_wcswidth' function.

## v0.1.4

### Internal

- Removed redundant build options from cmake files.
- Added build for arm platform with drone.ci.

## v0.1.3

### Internal

- Fixed error with incorrect types when determine class of 'wchar_t' symbol for platforms with unsigned 'wchar_t'.

## v0.1.2

### Internal

- Removed '-Werror' flag from the build process.

## v0.1.1

### Internal

- Add library version and soversion to the built library.

## v0.1.0

Initial release
