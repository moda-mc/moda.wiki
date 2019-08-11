A Moda repository is a json file on a webserver (or some sort of backend script that produces json).

* **name**: repository name _(string)_
* **modules**: modules _(array)_
  * **name**: module name _(string)_
  * **description**: module description, for multiple lines use \n _(string)_
  * **author**: module author (can be comma separated string if multiple authors) _(string)_
  * **source**: link to source code (optional, but must be a valid url if present) _(string)_
  * **website**: link to website (optional, but must be a valid url if present) _(string)_
  * **default**: whether this module should be downloaded by default (optional) _(string)_
  * **versions**: available versions for this module _(array)_
    * **build**: build number (increment by one each new version, used to determine latest version) _(integer)_
    * **version**: user friendly version string (e.g. 1.4.5, but can be any string) _(string)_
    * **changelog**: state changes in this version (use \n for newlines) _(string)_
    * **download**: download url (direct url, no redirects) _(string)_
    * **minecraft_versions**: supported Minecraft versions (todo: add wiki page) _(integer)_

A repository index file is a copy of the repository json from the webserver, with one added key: `index_time` (long), the `System.currentTimeMillis()` timestamp at which the repository was last indexed.
