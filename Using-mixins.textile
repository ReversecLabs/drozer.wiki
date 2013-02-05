Mercury provides a number of Mixins that provide easy APIs to access commonly used functionality. These are available in the @mwr.droidhg.modules.common@ package:

* [[Assets|Assets Mixin]]
* [[BusyBox|BusyBox Mixin]]
* [[FileSystem|FileSystem Mixin]]
* [[ClassLoader|ClassLoader Mixin]]
* [[PackageManager|PackageManager Mixin]]
* [[Provider|Provider Mixin]]
* [[Strings|Strings Mixin]]
* [[ZipFile|ZipFile Mixin]]

To use a mixin, your module class must extend it using Python's multiple inheritance:

```python
from mwr.droidhg.modules import common, Module

class GetInteger(Module, common.ClassLoader, common.PackageManager):
    pass
```