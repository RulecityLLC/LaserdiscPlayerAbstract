# LaserDiscPlayerAbstract
An abstract laserdisc player, concerned mostly with mimicking play/pause/search commands and handling VBI data.

## Libraries

- `ldp_abst` (C): the player abstraction and VBICompact.  Builds for AVR as well as desktop platforms.
- `ldp_abst_util` (C++): VBIParse.  It needs the C++ standard library, so it is built and installed by default only when that library is available (not for AVR).  Use `-DLDP_ABST_BUILD_UTIL=ON` or `OFF` to override.

Both are installed by `cmake --install` and exported by `find_package(ldp_abst)`.
