# MAMEexclude
Excel spreadsheet that allows to build an exclude list from CatVer and parse ClrMAME Pro output to build a clean list of missing MAME sets and samples. Does NOT need to download any MAME build (although if you want to run a ClrMAME scan, you need a DAT file), it works from CatVer only: https://www.progettosnaps.net/catver/

Check "Instructions" sheet for how to use.

Includes:
1. Macros for parsing CatVer and creating a list of sets to exclude based on a custom list of categories to exclude. You can manually add other sets, such as "multi monitor" sets or large sets such as CHD. To build those lists, I personally use SysExporter (https://www.nirsoft.net/utils/sysexp.html) with ARCADE64 (https://messui.1emulation.com/arcade/).
2. Instructions on how to use this list to be excluded from a ClrMAME Pro scan.
3. Macro for parsing a ClrMAME Pro log file and create a clean list of missing sets and samples (excluding sets listed in the "exclude" list, even if you didn't customise the scan in ClrMAME Pro as explained in point 2 above).

Other similar tools to check out:
* https://github.com/cosmo0/arcade-manager: it is a ridiculously and needlessly large package, and all the pre-built lists are vastly out of date.
* https://github.com/retro-arcade-games/mame-data-manager: no binary released, so thanks for nothing.
* https://github.com/Cyborgbob/MAME-Smart-ROM-Sorter: binary released and not ridiculous size, so you may want to check it out.
