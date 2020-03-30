A metadata file is a json file placed adjacent to a module jar file, with the same name as the module jar file but a `.json` extension. 
It is a copy of [the module object in its repository](https://github.com/ModaPlugin/Moda/wiki/Repository), with a number of changes:
- No `versions` array
- New `downloaded_build` key. This is an integer that is set to the build number of the module's current version. In a development environment, this can be set to 0.
- New `downloaded_version` key. This is a string that displays the user-friendly stylised version number.

Moda needs metadata to display accurate descriptions, version and build numbers, and other important metadata in the "switchboard" GUI.