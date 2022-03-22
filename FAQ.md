
## Can I use the latest version of UE4?
No.<br>
The file format differs from version to version. <br>
Only ver 4.18.3 will work.

## I got `Skeletons are not the same.`
The number of bones should be the same as the original one.<br>
Maybe UE4 added an extra bone as a root bone.<br>
Make sure the armature name is `Armature` in Blender.<br>
![armature](https://user-images.githubusercontent.com/69258547/159540329-3a190702-6ba0-483f-8686-a95d01a2076a.png)

## I got `Unknown material name has been detected.`
You can't import new materials.<br>
Use the same material names as the original ones.