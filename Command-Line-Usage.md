You can use our tool with the Command-line.

```
#for non-Python users
src\main.exe ff7r_file [ue4_18_file] save_folder [--mode=mode] [options]

#for Python users
python src\main.py ff7r_file [ue4_18_file] save_folder [--mode=mode] [options]
```

- `ff7r_file`: .uexp file extracted from FF7R
- `ue4_18_file`: .uexp file exported from UE4.18
- `save_folder`: New uasset files will be generated here.
- `mode`: The following modes are available.
   - `import`: Imports LODs and bones. Default mode. This mode has some bugs. Please use with `--only_mesh` option.
   - `export`: Exports gltf mesh.
   - `dumpBuffers`: Dumps buffers LODs have.
   - `valid`: Checks if the script can parse or not.
- `--verbose`: Shows log.
- `--only_mesh`: Does not import bones.
- `--dont_remove_KDI`: Does not remove KDI buffers.
- `--author=*`: Embeds your name into uassets. You can check the author name with valid mode.
- `--only_phy_bones`: Does not import bones except phy bones.
- `--ignore_material_names`: Ignores material name conflictions.

### Example
```
set ff7r_file=original\Model\PC0000_00.uexp
set ue4_18_file=cooked\Model\PC0000_00.uexp
set save_folder=injected

src\main.exe %ff7r_file% %ue4_18_file% %save_folder% --ignore_material_names
pause
```