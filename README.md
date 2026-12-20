# DeepSeek-chan Live2D AssetBundle Builder

This repository is the target for the Cubism SDK-compatible Unity AssetBundle test project.

## Required project upload

Upload and extract the contents of `DeepSeek-chan_Cubism_Unity6_BuildProject.zip` into the repository root. The expected files include:

- `Assets/Live2D/DeepSeekChan/`
- `Assets/Editor/DeepSeekChanBundleBuilder.cs`
- `Packages/manifest.json`
- `ProjectSettings/ProjectVersion.txt`
- `ThirdParty/CubismSdkForUnity.unitypackage` (official SDK package; not redistributed here)
- `.github/workflows/build-live2d-bundle.yml`

The repository is currently empty, so the Unity project archive itself still needs to be uploaded. Do not commit Unity license files or credentials.

## Build requirements

1. Add the official Cubism SDK for Unity URP package at `ThirdParty/CubismSdkForUnity.unitypackage`.
2. Add your own Unity license file contents as the Actions secret `UNITY_LICENSE`.
3. Run the workflow **Build DeepSeek-chan Cubism AssetBundle** and choose Android or StandaloneWindows64.

The workflow will upload the resulting `.ab` and verification report as an Actions artifact. The final AssetBundle is not produced until this remote build succeeds.
