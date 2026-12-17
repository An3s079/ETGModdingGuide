# Making Asset bundles

### Difficulty: 5/10 <img src="../.gitbook/assets/difficulty_5.png" alt="" data-size="original">&#x20;

Making asset bundles are a way to use real prefabs in gungeon.&#x20;

## Creating Asset Bundles

You need to download unity and download version 2017.4.40 so that the asset bundles you make are compatible with gungeon. <br>

They can be located here:

{% embed url="https://unity3d.com/get-unity/download/archive" %}

Create a new folder called Editor:<br>

![](<../.gitbook/assets/image (182).png>)

And inside the floder create a c# script and call It CreateAssetBundles.\
To do this right click and select create>C# script

![](<../.gitbook/assets/image (20).png>)

![](<../.gitbook/assets/image (165).png>)

Now open the script and paste this code in:

```csharp
using UnityEngine;
using UnityEditor;
using System.IO;
using UnityEngine.UI;

public class CreateAssetBundles
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        string assetBundleDirectory = "Assets/StreamingAssets";
        if (!Directory.Exists(Application.streamingAssetsPath))
        {
            Directory.CreateDirectory(assetBundleDirectory);
        }
        BuildPipeline.BuildAssetBundles(assetBundleDirectory, BuildAssetBundleOptions.None, EditorUserBuildSettings.activeBuildTarget);
    }
}
```

Go back to the assets folder and create a new folder called BundledAssets, this will contain all the gameobjects, textures, etc.\
\
select the object you want to be part of the asset bundle and go to the bottom of the inspector panel

create a new assetbundle

![](<../.gitbook/assets/image (47).png>)

![](<../.gitbook/assets/image (158).png>)

and then any object you want in the assetbundle will go under the one you made.

click the assets tab at the top left and go to the bottom where it says build assetbundles.

## Loading the AssetBundle&#x20;

in your mod drop this file in.

{% file src="../.gitbook/assets/AssetBundleLoader (1).cs" %}

in your module add\
`public static AssetBundle ModAssets;`



before you load anything from this asset bundle do \
`ModAssets = AssetBundleLoader.LoadAssetBundleFromLiterallyAnywhere("assetbundlename");`&#x20;

## Loading objects from the AssetBundle

to load an object use \
`ModAssets.LoadAsset<ObjectType>("object name");`

for example, if it's a gameObject use

`ModAssets.LoadAsset<GameObject>("object name");`
