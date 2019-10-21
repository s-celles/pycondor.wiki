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

* Fix `.fpl` parsing for some files
  * Multilines (add indent) Description/Text
  * Useless character before [Section]

* `paths_default` dictionary should change when `condor_path` is not `condor_path_default`

* Create elevation chart
  * see https://developers.google.com/maps/documentation/elevation/#CreatingElevationCharts

# Done
* Create Google Earth .kml files using a XML writer with contextlib (like https://github.com/Turbo87/aerofiles/blob/master/aerofiles/xcsoar/writer.py#L107 )
or http://www.yattag.org/ https://github.com/leforestier/yattag

* Google Map: create `flightPlanCoordinates` from JSONified task dataframe `jsonTask`

* output to Google Maps (using Google Maps API)
    (using Jinja2 template)
* output XCSoar 6 file
    http://git.xcsoar.org/cgit/max/xcsoar.git/tree/src/Task
    using aerofiles library http://aerofiles.readthedocs.org/ https://github.com/Turbo87/aerofiles/
* output to Google Earth (kml) using pyKML
* generate a Condor Landscapes resume JSON file with `.trn` settings (XMax, YMax) and (Lat, Lon) of 4 corners points for all installed sceneries.
    see condor2data
* convert several tasks files (using glob and wildcard *.fpl)

* script to validate Flight Track Records (.ftr) files)

* Fix output UnicodeDecodeError (.tsk, .xls)
  * UnicodeDecodeError: 'ascii' codec can't decode byte 0xe9 in position 19: ordinal not in range(128)
  * add --fixencoding/--no-fixencoding flag

# Condor technical playground
* Display a flight track file .ftr inside Google Earth
  * need to know / reverse eng file format
  * animate using https://developers.google.com/kml/documentation/time

* Display NMEA message
  * see usage of VSPE (Virtual Serial Ports Emulator) https://www.youtube.com/watch?v=YfGrp_Eq78o

* A task sample as Pandas DataFrame

```
import pandas as pd
df_task = pd.DataFrame({
    "Airport": [1, 0, 0, 0, 0, 1],
    "Name": ["Saint Auban", "Go", "Coupe S", "3 Eveches", "DORMILLOUSE FORT", "Saint Auban"],
    "Lat": [44.054901123046875, 44.015087127685547, 44.053600311279297, 44.288883209228516, 44.414447784423828, 44.054901123046875],
    "Lon": [5.9840002059936523, 6.0107221603393555, 6.3285999298095703, 6.5361166000366211, 6.3811173439025879, 5.9840002059936523],
    "Altitude": [1500, 1500, 1600, 2700, 2200, 1500]
})
```

* Google Earth KML -> KMZ

* http://www.condorsim.fr/wiki/doku.php/utilitaires:utilitaires

* Create automatically some FAI triangles given some constraints (use a Constraint Solving Problem resolver such as python-constraint ?)
  * see OLC FAI/IGC triangle rules
  * see scoring

* IGC Python package
  * http://carrier.csi.cam.ac.uk/forsterlewis/soaring/igc_file_format/igc_format_2008.html
  * https://github.com/twpayne/igc2kmz
  * https://github.com/rochaporto/soaring/blob/master/python/igc.py

* Open Web Globe http://www.openwebglobe.org/

* Ayvri https://ayvri.com/ <- Doarama http://www.doarama.com/