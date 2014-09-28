# Python development

## Get version
```
import pyvshadow

pyvshadow.get_version()
```

## Open volume
```
import pyvshadow

vshadow_volume = pyvshadow.volume()

vshadow_volume.open("image.raw")

vshadow_volume.close()
```

**Note that the explicit call to close is not required.**

## Open volume using a file-like object
```
import pyvshadow

file_object = open("image.raw", "rb")

vshadow_volume = pyvshadow.volume()

vshadow_volume.open_file_object(file_object)

vshadow_volume.close()
```

**Note that the explicit call to close is not required.**

## Combining pyvshadow with pytsk3
```
import pytsk3
import pyvshadow

class Vshadow_Store_Img_Info(pytsk3.Img_Info):
  def __init__(self, store):
    self.store = store
    super(Vshadow_Store_Img_Info, self).__init__()

  def close(self):
    self.store = None

  def read(self, offset, size):
    self.store.seek(offset)
    return self.store.read(size)

  def get_size(self):
    return self.store.get_size()


# Since opening the VSS volume is expensive it is recommended
# to do this once and pass the corresponding store object
# to the pytsk3.Img_Info derived object.
volume = pyvshadow.volume()

volume.open("vss_volume.raw")

most_recent_store = volume.get_store(volume.number_of_stores - 1)

img = Vshadow_Store_Img_Info(most_recent_store)

fsi = pytsk3.FS_Info(img)
```
## Also see
```
import pyvshadow

help(pyvshadow)
help(pyvshadow.volume)
```
