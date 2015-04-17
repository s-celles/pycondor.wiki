ToDo list


output XCSoar 6 file
http://git.xcsoar.org/cgit/max/xcsoar.git/tree/src/Task
either using a Jinja2 template
or using aerofiles library http://aerofiles.readthedocs.org/ https://github.com/Turbo87/aerofiles/

output to Google Maps (using Google Maps API)

generate a YAML file with .trn settings (XMax, YMax) and (Lat, Lon) of 4 points for all installed sceneries.

use pyproj https://github.com/jswhit/pyproj or gdal http://trac.osgeo.org/gdal/wiki/GdalOgrInPython
to calculate Lat, Lon from YAML file (without DLL)
compare with (Lat, Lon) of XYToLat(PosX, PosY), XYToLon(PosX, PosY)
