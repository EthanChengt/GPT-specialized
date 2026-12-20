# DeepSeek-chan Live2D AssetBundle Builder

This repository builds a Cubism SDK-compatible Unity AssetBundle from the supplied DeepSeek-chan Live2D model files.

## Files currently stored in this repository

The Unity project archive is stored as three ordered chunks:

- `DeepSeek-chan-project.part00`
- `DeepSeek-chan-project.part01`
- `DeepSeek-chan-project.part02`

The official Cubism SDK distribution ZIP is stored as two ordered chunks:

- `CubismSdkForUnity-5-r.6.2.zip.001`
- `CubismSdkForUnity-5-r.6.2.zip.002`

The GitHub Actions workflow reassembles both archives, validates them, extracts the Unity project, locates the SDK `.unitypackage`, and places it at:

`ThirdParty/CubismSdkForUnity.unitypackage`

The workflow does not require manually uploading an already-extracted Unity project or renaming the SDK archive.

## Build

1. Configure Unity activation under repository Settings > Secrets and variables > Actions. For Personal, add `UNITY_LICENSE` (the contents of your Unity `.ulf` file), `UNITY_EMAIL`, and `UNITY_PASSWORD`. For Professional, add `UNITY_SERIAL`, `UNITY_EMAIL`, and `UNITY_PASSWORD`.
2. Open **Actions** and select **Build DeepSeek-chan Cubism AssetBundle**.
3. Select `Android` or `StandaloneWindows64`, then run the workflow.

A push that changes the workflow, project chunks, or SDK chunks also starts an Android build automatically.

The workflow checks the MOC3/model files, imports the Cubism SDK through the Unity Editor build method, verifies the imported Cubism runtime, builds the AssetBundle, and uploads the output directory as an Actions artifact. The final `.ab` is not considered complete until the workflow succeeds and the artifact exists.

## License and repository visibility

The Cubism SDK distribution is subject to the Live2D license agreements. This repository is currently public and contains the SDK archive chunks; verify that your license permits this storage and access. If it does not, change the repository to private and review access before continuing. Do not publish Unity license credentials or add them to the repository.


## Build a real Cubism AssetBundle without a local Unity Hub

If you do not have a computer available to create a `.ulf` file, use the manual workflow:

**Actions → Build DeepSeek-chan Cubism AssetBundle (auto Personal license) → Run workflow**

This workflow requests Unity's activation file on the GitHub runner, obtains a Unity Personal license using the credentials stored in GitHub Actions Secrets, then imports Cubism SDK and builds the AssetBundle. The generated license file remains on the temporary runner and is not uploaded as an artifact.

Before running it, create or use a Unity account with an eligible Personal license and add these repository secrets under **Settings → Secrets and variables → Actions**:

- `UNITY_EMAIL`: Unity account email.
- `UNITY_PASSWORD`: Unity account password.
- `UNITY_TOTP_KEY` (optional): authenticator-app TOTP setup key, if the account uses authenticator-based two-factor authentication.
- `EMAIL_PASSWORD` (optional): email-provider app password, if Unity sends sign-in verification codes by email and IMAP access is needed.

Never put these values in repository files, workflow inputs, or commit messages. The workflow is manual-dispatch only; it does not run on every push.

After a successful run, download the artifact named `DeepSeek-chan-Android-real-AssetBundle` (or the Windows variant). Its verification report records the serialized Unity object types found in the bundle. This is a genuine Unity-serialized AssetBundle, but successful parsing alone does not prove that a game runtime can instantiate the Cubism model.
