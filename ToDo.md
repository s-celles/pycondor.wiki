# ToDo list

* Add unit tests (nose) and continuous integration (Travis)

* Create a pip package

* XCSoar: manage angle for each kind of turn points / sectors
  * see https://github.com/mpusz/Condor2Nav
  * see `condor2nav::CTargetXCSoar6::TaskDump` in `targetXCSoar6.cpp`
  * see `condor2nav::CTargetXCSoarCommon::TaskProcess` in `targetXCSoarCommon.cpp`
  * see `Deg2Rad`, `Rad2Deg` in `tools.cpp` -> `math.degrees(x)` and `math.radians(x)`
  * see `condor2nav::CTargetXCSoarCommon::WaypointBearing` in `targetXCSoarCommon.cpp`

* use pyproj https://github.com/jswhit/pyproj or gdal http://trac.osgeo.org/gdal/wiki/GdalOgrInPython
to calculate Lat, Lon from Condor Landscape resume file (without DLL)
compare with (Lat, Lon) of `NaviCon.XYToLat(PosX, PosY)`, `NaviCon.XYToLon(PosX, PosY)`

  * see http://gis.stackexchange.com/questions/143104/reverse-parameters-of-a-projection-map

* NaviCon should be an object which inherits WinDLL and 2 others methods should be written: `GetMaxXY` (which returns a tuple `(GetMaxX(), GetMaxY())` ) and `XYToLatLon` (which returns a tuple `(XYToLat(x, y), XYToLon(x, y))` )

* Google Earth: add turn point number and name (annotate)

* Google Earth: change line width and color

* Google Earth: create a virtual Google Earth tour of task

* Google Earth: fix line (which can be inside ground)

* Skylines integration https://github.com/skylines-project/skylines

* Fix .fpl parsing for some files
  * Multilines (add indent) Description/Text
  * Useless character before [Section]

* Fix output UnicodeDecodeError (.tsk, .xls)
  * UnicodeDecodeError: 'ascii' codec can't decode byte 0xe9 in position 19: ordinal not in range(128)

# Done
* output to Google Maps (using Google Maps API)
    (using Jinja2 template)
* output XCSoar 6 file
    http://git.xcsoar.org/cgit/max/xcsoar.git/tree/src/Task
    using aerofiles library http://aerofiles.readthedocs.org/ https://github.com/Turbo87/aerofiles/
* output to Google Earth (kml) using pyKML
* generate a Condor Landscapes resume JSON file with `.trn` settings (XMax, YMax) and (Lat, Lon) of 4 corners points for all installed sceneries.
    see condor2data
* convert several tasks files (using glob and wildcard *.fpl)

# Condor technical playground
* Display a flight track file .ftr inside Google Earth
  * need to know / reverse eng file format
* Display NMEA message
  * see usage of VSPE (Virtual Serial Ports Emulator) https://www.youtube.com/watch?v=YfGrp_Eq78o