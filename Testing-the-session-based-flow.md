This page describes how to test the session-based flow for the FPS Starter Project.

# Build Workers

1. Open the FPS Starter Project in Unity.
1. For both the `FPS-Client` and `FPS-MobileClient` scenes:
    1. Find the `ClientWorkerConnector` GameObject in the hierarchy.
    1. In the inspector, find the `Connection State Machine` MonoBehaviour and uncollapse the `Blackboard` field.
    1. Tick the `UseSessionFlow` checkbox.
    1. Save the GameObject and Scene.
1. For the `FPS-SimulatedPlayerCoordinator` scene:
    1. Find the `SimulatedPlayerCoordinatorWorker` GameObject in the hierarchy.
    1. Tick the `UseSessionFlow` checkbox.
    1. Save the Gameobject and Scene.
1. Open the GDK tools configuration menu (SpatialOS > GDK tools configuration).
1. Check `Save token to file` and save the configuration.
1. Generate a dev auth token by selecting: SpatialOS > Dev Authentication Token > Generate Token.
1. Build all workers for cloud.
1. Open the Deployment Launcher window (SpatialOS > Deployment Launcher) and upload your assembly. Take note of the name of the assembly.

# Setup Deployment Manager

1. Clone the [deployment manager](https://github.com/spatialos/deployment-manager) repository side-by-side with the FPS starter project.
2. Open `config/spatialos.json` and replace `YourProject` with your target SpatialOS project.
3. Open `Deploymentmanager/config.json`:
	1. Replace `YourClient` with `UnityClient`.
	2. Replace `YourAssembly` with the assembly you uploaded earlier.
	3. Set the `NumberOfDeployments` to at least 2 to test connecting to different deployments.

# Run Deployment Manager

<details><summary>Windows</summary>
<p>

1. ```powershell ./build-nuget-packages.ps1```
2. ```powershell ./generate-service-account-token.ps1 <your_project_name> 1```
3. ```powershell ./publish-windows-workers.ps1 ../gdk-for-unity-fps-starter-project/session_launch.json ../gdk-for-unity-fps-starter-project/snapshots/session.snapshot```
4. ```powershell ./local-launch.ps1```

</p>
</details>

<details><summary>MacOS</summary>
<p>

1. ```./build-nuget-packages.sh```
2. ```./generate-service-account-token.sh <your_project_name> 1```
3. ```./publish-macos-workers.sh ../gdk-for-unity-fps-starter-project/session_launch.json ../gdk-for-unity-fps-starter-project/snapshots/session.snapshot```
4. ```./local-launch.sh```

</p>
</details>

# Testing

As soon as `deployment_0` has started, you can run a client either in the Editor, on a mobile device, or through the SpatialOS launcher.

What to check:
- The buttons on the UI work as expected.
- You can only connect to deployments that are available.
- Start a match and play until it is done.
- Check that results screen looks correct. Try to connect to another match.
