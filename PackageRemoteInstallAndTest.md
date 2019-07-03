# MacOS

## package and release

* To create an app bundle instead, do NOT use the command: `make package`. This would create a .dmg file with an app bundle inside, however this package will be unusable on any other computer than the one it was built on.

* check that all the relative paths are generic:

          otool -L  ...

* do not forget to validate the package on a different (clean, factory reset) computer before making it available.