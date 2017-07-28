```python
#!/usr/bin/env python
import math
valhalla_tiles = [{'level': 2, 'size': 0.25}, {'level': 1, 'size': 1.0}, {'level': 0, 'size': 4.0}]

def url_suffix(tile_level, tile_id):
  #get the right tile_set definition for level we want
  tile_set = filter(lambda x: x['level'] == tile_level, valhalla_tiles)[0]
  #get the maximum tile_id for that tile_set
  max_id = int(360.0/tile_set['size'] * 180.0/tile_set['size']) - 1
  print max_id
  #get the number of directories, we need 3 digits per directory
  num_dirs = int(math.ceil(len(str(max_id)) / 3.0))
  #zero pad the string of the number so it has the proper amount of digits
  suffix = list(str(tile_id).zfill(3 * num_dirs))
  #add in the directory separators
  for i in range(0, num_dirs):
    suffix.insert(i * 3 + i, '/')
  #add in the level at the beginning and turn the list back into a string
  suffix = '/' + str(tile_level) + ''.join(suffix) 
  return suffix


print url_suffix(2, 1036752)
print url_suffix(2, 42)
print url_suffix(1, 54)
print url_suffix(1, 64001)
print url_suffix(0, 79)
print url_suffix(0, 4001)
```