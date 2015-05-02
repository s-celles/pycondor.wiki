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

* Google Map: create `flightPlanCoordinates` from JSONified task dataframe

```
var jsonTask = {"Airport":{"0":1,"1":0,"2":0,"3":0,"4":0,"5":1},"Altitude":{"0":1500.0,"1":1500.0,"2":1600.0,"3":2700.0,"4":2200.0,"5":1500.0},"Angle":{"0":8105.0,"1":90.0,"2":360.0,"3":360.0,"4":360.0,"5":180.0},"Azimuth":{"0":0.0,"1":0.0,"2":0.0,"3":0.0,"4":0.0,"5":0.0},"Height":{"0":5000.0,"1":2500.0,"2":5000.0,"3":5000.0,"4":5000.0,"5":5000.0},"Name":{"0":"Saint Auban","1":"Go","2":"Coupe S","3":"3 Eveches","4":"DORMILLOUSE FORT","5":"Saint Auban"},"PosX":{"0":144740.828125,"1":142760.828125,"2":117142.2265625,"3":99735.8203125,"4":111656.5078125,"5":144740.828125},"PosY":{"0":96078.7265625,"1":91578.7265625,"2":94980.953125,"3":120593.0859375,"4":134922.265625,"5":96078.7265625},"PosZ":{"0":450.0,"1":810.0,"2":1543.0,"3":2663.0,"4":2159.0,"5":450.0},"Radius":{"0":3000.0,"1":3000.0,"2":500.0,"3":1000.0,"4":500.0,"5":3000.0},"SectorType":{"0":0,"1":0,"2":0,"3":0,"4":0,"5":0},"Width":{"0":0.0,"1":0.0,"2":0.0,"3":0.0,"4":0.0,"5":0.0},"Lat":{"0":44.054901123,"1":44.0150871277,"2":44.0536003113,"3":44.2888832092,"4":44.4144477844,"5":44.054901123},"Lon":{"0":5.984000206,"1":6.0107221603,"2":6.3285999298,"3":6.5361166,"4":6.3811173439,"5":5.984000206},"Bearing":{"0":154.2327355124,"1":80.3236081324,"2":32.2458074649,"3":318.6197381618,"4":218.4952612315,"5":null},"DistanceToGo":{"0":4.91553261,"1":25.7696565365,"2":30.9578134845,"3":18.623293121,"4":50.9837990442,"5":null},"DistanceToGoSum":{"0":0.0,"1":4.91553261,"2":30.6851891466,"3":61.643002631,"4":80.266295752,"5":131.2500947962},"DistanceToGoSumRev":{"0":131.2500947962,"1":126.3345621862,"2":100.5649056497,"3":69.6070921652,"4":50.9837990442,"5":0.0},"Type":{"0":"Start","1":"Turn","2":"Turn","3":"Turn","4":"Turn","5":"Finish"},"ObservationZone":{"0":{"radius":500},"1":{"radius":1000},"2":{"radius":1000},"3":{"radius":1000},"4":{"radius":1000},"5":{"length":500}}};


var flightPlanCoordinates = [
    new google.maps.LatLng(44.054901123, 5.98400020599),
    new google.maps.LatLng(44.0150871277, 6.01072216034),
    new google.maps.LatLng(44.0536003113, 6.32859992981),
    new google.maps.LatLng(44.2888832092, 6.53611660004),
    new google.maps.LatLng(44.4144477844, 6.3811173439),
    new google.maps.LatLng(44.054901123, 5.98400020599),
];`
```

* Google Earth: add turn point number and name (annotate)

* Google Earth: change line width and color

* Google Earth: create a virtual Google Earth tour of task

* Google Earth: fix line (which can be inside ground)

* Skylines integration https://github.com/skylines-project/skylines

* Fix `.fpl` parsing for some files
  * Multilines (add indent) Description/Text
  * Useless character before [Section]

* `paths_default` dictionary should change when `condor_path` is not `condor_path_default`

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

* script to validate Flight Track Records (.ftr) files)

* Fix output UnicodeDecodeError (.tsk, .xls)
  * UnicodeDecodeError: 'ascii' codec can't decode byte 0xe9 in position 19: ordinal not in range(128)
  * add --fixencoding/--no-fixencoding flag

# Condor technical playground
* Display a flight track file .ftr inside Google Earth
  * need to know / reverse eng file format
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

* Create KML using a XML writer with contextlib (like https://github.com/Turbo87/aerofiles/blob/master/aerofiles/xcsoar/writer.py#L107 )
