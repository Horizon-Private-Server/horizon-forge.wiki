Forge maps support git for version control and collaboration. Below is a guide for hosting your map on GitHub.

# Examples

- [Valix Lighthouse Survival Map](https://github.com/Dnawrkshp/survival_valix)
- [Torval Ruins Survival Map](https://github.com/Dnawrkshp/survival_torval)

# Requirements

To add Git version control to your own map you will need to install Git LFS to host the larger asset files (ie models, textures). You will only need to host the `Assets/Maps/YOURMAP/` folder. The respective `/level/YOURMAP/` folder will automatically be regenerated from the base map if it is not found.

1. A Forge map
2. Git
3. Git LFS
4. GitHub account

# Setup Local Repo

First, open a terminal/powershell window and run the following commands to initialize the git repository. Replace the path below with the path to your custom map folder.

```sh
cd ~/horizon-forge/Assets/Maps/MYMAP/
git init
git lfs install
```

# Initialize LFS Rules

Next, you'll want to save the below text into a file called `.gitattributes` at the root of your repository. This file is required for git to know which file types should be hosted on LFS, as well as how to handle automatic merging for unity file types.

```
# Define macros (only works in top-level gitattributes files)
[attr]lfs               filter=lfs diff=lfs merge=lfs -text
[attr]unity-yaml        merge=unityyamlmerge eol=lf linguist-language=yaml

# Optionally collapse Unity-generated files on GitHub diffs
# [attr]unity-yaml        merge=unityyamlmerge text linguist-language=yaml linguist-generated

# Unity files
*.cginc                 text
*.compute               text linguist-language=hlsl
*.cs                    text diff=csharp
*.raytrace              text linguist-language=hlsl
*.shader                text

# Unity JSON files
*.asmdef                text linguist-language=json
*.asmref                text linguist-language=json
*.index                 text linguist-language=json
*.inputactions          text linguist-language=json
*.shadergraph           text linguist-language=json
*.shadersubgraph        text linguist-language=json

# Unity UI Toolkit files
*.tss                   text diff=css linguist-language=css
*.uss                   text diff=css linguist-language=css
*.uxml                  text linguist-language=xml linguist-detectable

# Unity YAML
*.anim                  unity-yaml
*.asset                 unity-yaml
*.brush                 unity-yaml
*.controller            unity-yaml
*.flare                 unity-yaml
*.fontsettings          unity-yaml
*.giparams              unity-yaml
*.guiskin               unity-yaml
*.lighting              unity-yaml
*.mask                  unity-yaml
*.mat                   unity-yaml
*.meta                  unity-yaml
*.mixer                 unity-yaml
*.overrideController    unity-yaml
*.playable              unity-yaml
*.prefab                unity-yaml
*.preset                unity-yaml
*.renderTexture         unity-yaml
*.scenetemplate         unity-yaml
*.shadervariants        unity-yaml
*.signal                unity-yaml
*.spriteatlas           unity-yaml
*.spriteatlasv2         unity-yaml
*.terrainlayer          unity-yaml
*.unity                 unity-yaml

# "physic" for 3D but "physics" for 2D
*.physicMaterial        unity-yaml
*.physicsMaterial2D     unity-yaml

# Exclude third-party plugins from GitHub stats
Assets/Plugins/**       linguist-vendored

# Unity LFS
*.cubemap               lfs
*.unitypackage          lfs

# 3D models
*.3dm                   lfs
*.3ds                   lfs
*.blend                 lfs
*.c4d                   lfs
*.collada               lfs
*.dae                   lfs
*.dxf                   lfs
*.FBX                   lfs
*.fbx                   lfs
*.jas                   lfs
*.lws                   lfs
*.lxo                   lfs
*.ma                    lfs
*.max                   lfs
*.mb                    lfs
*.obj                   lfs
*.ply                   lfs
*.skp                   lfs
*.stl                   lfs
*.ztl                   lfs

# Audio
*.aif                   lfs
*.aiff                  lfs
*.it                    lfs
*.mod                   lfs
*.mp3                   lfs
*.ogg                   lfs
*.s3m                   lfs
*.wav                   lfs
*.xm                    lfs

# Video
*.asf                   lfs
*.avi                   lfs
*.flv                   lfs
*.mov                   lfs
*.mp4                   lfs
*.mpeg                  lfs
*.mpg                   lfs
*.ogv                   lfs
*.wmv                   lfs

# Images
*.bmp                   lfs
*.exr                   lfs
*.gif                   lfs
*.hdr                   lfs
*.iff                   lfs
*.jpeg                  lfs
*.jpg                   lfs
*.pict                  lfs
*.png                   lfs
*.psd                   lfs
*.tga                   lfs
*.tif                   lfs
*.tiff                  lfs
*.webp                  lfs

# Compressed Archive
*.7z                    lfs
*.bz2                   lfs
*.gz                    lfs
*.rar                   lfs
*.tar                   lfs
*.zip                   lfs

# Compiled Dynamic Library
*.dll                   lfs
*.pdb                   lfs
*.so                    lfs

# Fonts
*.otf                   lfs
*.ttf                   lfs

# Executable/Installer
*.apk                   lfs
*.exe                   lfs

# Documents
*.pdf                   lfs

# ETC
*.a                     lfs
*.reason                lfs
*.rns                   lfs

# Spine export file for Unity
*.skel.bytes            lfs
```

# Commit

Use the following commands to make the first commit.

```sh
git add .
git commit -m "initial commit"
```

# Hosting on GitHub

Create a new, empty repository in GitHub. GitHub will provide you a set of commands to use to tell your local repo to push to the new GitHub repo. The commands will look something like this:

```sh
git remote add origin https://github.com/USERNAME/REPO.git
git push -u origin master
```

# Collaborate!

Now you and your friends can use the full suite of git/github tools to work on maps together.
