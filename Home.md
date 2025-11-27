
## Setup New Mod

1. Setup git submodule:
```
mkdir external
git submodule add https://github.com/ArthurHub/F4VRCommonFramework.git external/F4VRCommonFramework
git submodule update --init --recursive
```

2. Copy all/relevant files from `mod-template` folder.

3. Rename all occurrences of "MyMod" in the template files.