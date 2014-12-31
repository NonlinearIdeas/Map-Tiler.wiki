# Map Tiler
The Map Tiler is a python script designed to turn a map constructed from multiple layers into a tileset and xml file that can be used in the [Tiled Map Editor](http://www.mapeditor.org/).

***
# Table of Contents
* [Features](https://github.com/NonlinearIdeas/Map-Tiler/wiki#features)
* [Usage](https://github.com/NonlinearIdeas/Map-Tiler/wiki#usage)
* [Dependencies](https://github.com/NonlinearIdeas/Map-Tiler/wiki#dependencies)
* [Future Work](https://github.com/NonlinearIdeas/Map-Tiler/wiki#future-work)
* [Known Issues](https://github.com/NonlinearIdeas/Map-Tiler/wiki#known-issues)

***
# Features
* Automatically merges duplicate tiles by checking for one of eight transformations (flipX, flipY, flipDiag).
* Allows you to specify an rectangle in the input image to use for processing.
* Allows you specify files individually on the command line or by a pattern or both.
* Allows you to specify the output file names.
* Generates tilesets as a power of 2 in width x height.  You can force it to be square or not.
* MIT Licensed

***
# Usage
See front matter in [MapTiler.py](https://github.com/NonlinearIdeas/Map-Tiler/blob/master/MapTiler.py) file.

*** 
# Dependencies
* Uses the Python Image Library
* Uses [docopt](http://docopt.org/) for the options parsing.  The file is included in the project.

***
# Future Work
* Modify the script so that it merges in the changes to an existing .tmx file if it already exists.  This will
help a lot in the work flow when you change the maps slightly.

***
# Known Issues
* None.