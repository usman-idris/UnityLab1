# UnityLab1

UnityLab1 is a small Unity project containing a sample 3D scene. The checked-in scene includes a sphere, a camera, and a directional light. The project also includes an 8 Ball texture and a corresponding material asset.

The repository currently contains scene and asset setup rather than implemented gameplay: no project-specific gameplay scripts were found during review.

## Technology

- Unity 2021.1.3f1
- Unity Test Framework package is listed in the project manifest; no test execution is claimed.

## Open the project

1. Install Unity Hub and the Unity Editor version recorded in `ProjectSettings/ProjectVersion.txt`.
2. In Unity Hub, choose **Add** and select the cloned repository folder.
3. Open the project and load `Assets/Scenes/SampleScene.unity`.

Unity imports the assets when the project opens. This repository does not document a build target or playable game flow.

## Repository contents

- `Assets/Scenes/SampleScene.unity`: sample 3D scene.
- `Assets/8 Ball Texture.png` and `Assets/Materials/8 Ball Texture.mat`: texture and material assets.
- `Packages/manifest.json`: Unity package dependencies.
- `ProjectSettings/ProjectVersion.txt`: Unity Editor version.

