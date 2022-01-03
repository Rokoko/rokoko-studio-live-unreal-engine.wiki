<h1 align="center">Rokoko Studio Live Plugin for Unreal Engine</h1>
<h2 align="center">You can find README.MD <br/> for the version you are interested, in the code</h2>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This plugin let's you stream animation data from Rokoko Studio into Unreal Engine to preview and work with all your motion capture data easily and intuitively.

Plugin version 

---

## Requirements
- Unreal Engine 4.23-5.0EA (please see notes below)
- Rokoko Studio 1.19.0

## Note about plugin versions
- 4.23-4.25 are Windows-tested only. (4.23 and 4.24 won't be supported after 1.11.1)
- 4.26-4.27 are both Windows and Mac-tested.
- 5.0EA is also only Windows-tested.

## Features
- Live stream data:
  * Up to five actors that can all include both body, face (52 blendshapes) and finger data at the same time.
  * Camera data
  * Props data
- Control Rokoko Studio from within Unreal Engine
 
Unreal Engine Demo project including a character already set up for live streaming from Rokoko Studio:
https://github.com/Rokoko/Unreal-Demo-Project
 
---

## Getting Started for Streaming

To learn more about how to use Virtual Production in Rokoko Studio, read our guide [here](https://support.rokoko.com/hc/en-us/sections/4410471709201-Unreal-Plugin). Or contact our Support!


### Setting up Studio Live for Unreal Engine streaming

**Make sure the model is ready for Studio Live**

Before importing your model into Unreal Engine. Make sure that the character's hands and fingers are modeled as close to the Newton model as possible, to get the best possible retargeting of finger animation. The fingers should be straight and the thumb pointing 45 degrees away from the other fingers.

Studio Live supports up to a 4 finger joint setup: Metacarpal, Proximal, Medial and Distal finger joint.

** Before you install the plugin **

Uninstall ANY previous Rokoko plugin that you may have installed manually. (It should be in C:\Program Files\Epic Games\UE_4.27\Engine\Plugins as “Smartsuit” folder, delete the file)

**Getting the plugin to work manualy**

_Note: You can skip this step by getting the plugin from the Unreal Engine marketplace:_

https://unrealengine.com/marketplace/en-US/product/smartsuit-plugin

For the plugin to work at its current state you need this development build of Rokoko Studio: [https://developer.cloud.unity3d.com/share/share.html?shareId=-koPxa5S4I](https://developer.cloud.unity3d.com/share/share.html?shareId=-koPxa5S4I)

Then you need to download the Studio Live plugin and install it manually by moving it into your Unreal project's **plugins folder:** [https://github.com/Rokoko/rokoko-studio-live-unreal-engine/tree/4.25_jsonv3/Plugins](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/tree/4.25_jsonv3/Plugins)

_Note: If your unreal project doesn't have a plugins folder, then create a folder called "Plugins"._

Now when you open your project a pop-up error will appear. Click yes to it and wait for it to build. If the building fails, you need to go into **Visual Studio Installer.**

Open up Visual Studio Installer and click on Individual Components. Then search for Unreal Engine Installer and install that. Now open the Demo project again and say yes to the pop-up and it should built.

If it still doesn't work install these optional packages under **desktop development with C++.**

** After you install **

Launch a project. Go to Edit>Plugins and search for “Rokoko Studio Live'' and in that section make sure the “Enabled” checkbox is checked. Then, restart your project

**Setting up the character inside Unreal Engine 4.26-4.27**

1. Import your character. A pop-up window will appear. Expand the “Mesh” tab and make sure “Use T0 as Ref Pose” and “Import Morph Targets” checkboxes are checked.
2. Right click on your Skeletal Mesh and click Create>Anim Blueprint. Rename it to something like “character_AnimBP”
3. Open the “character_AnimBP” and in the anim graph create a “Rokoko Body Pose” and a “Rokoko Face Pose” node. Connect them as shown below. (The “Component to Local” node will appear automatically)
*Note: You can skip any step regarding the “Rokoko Face Pose”, if you want to livestream just the body/hands.*
4. Create a variable, set it as “Name” and rename it something like “Rokoko Actor Name”.
5. Drag the “Rokoko Actor Name” variable into the graph, select “get Rokoko Actor name” and connect it to “Rokoko Body Pose” and “Rokoko Face Pose” inputs. Then, compile and save.
6. In the content browser, right-click, create a Blueprint class, expand the “All Classes” tab and create a “RokokoBodyMapData” and “RokokoFaceMapData” blueprint. Name them something like “character_boneMap” and “character_faceMap”.
7. Open the “character_boneMap” blueprint and write the names of the corresponding joints in the hierarchy. Compile and save the blueprint.(If you use the same joint naming on more characters you can reuse this asset).
8. Open the “character_faceMap” blueprint and write the names of the blendshape names you'd like to override(first, try not making any changes). (If you use the same blendshape names on more characters you can reuse this asset).  When done, compile and save.
9. Back in the “character_AnimBP” graph, create a variable, set it at “Rokoko Body Map Data” **as class reference** and name it something like “BodyMapRetargetAsset”. Compile and set its default value to the bone map you just created.
10. Drag the “BodyMapRetargetAsset” variable to the graph, select “get BodyMapRetarget Asset” and connect it to the “Retarget Asset” input of “Rokoko Body Pose” node.
11. Create one more variable, set it at “Rokoko Face Map Data” **as class reference** and name it something like “FaceMapRetargetAsset”. Compile and set its default value to the face map you just created.
12. Drag the “FaceMapRetargetAsset” variable to the graph, select “get FaceMapRetarget Asset” and connect it to the “Retarget Asset” input of “Rokoko Face Pose” node.
13. Note: Ignore the warnings!!
14. Right-click on the content browser and create an “Actor” blueprint class. Name it something like “character_BP”. Open it and on-top left, click on Add Component and select skeletal mesh.
15. To this skeletal mesh, apply your character’s skeleton and the Animation Blueprint you just created. Hit compile and save.
16. On the event graph of the “character_BP” drag the skeletal mesh to the graph. From its pin, drag and create a “Get Anim Instance” node. From its pin,drag and create a “Cast to character_AnimBP” node. From “Cast to character_AnimBP” blue pin drag and create a “Set Rokoko Actor Name”. Set the name as it is on your Actor Profile in Rokoko Studio. Connect the rest pins, Compile and Save the Blueprint.
17. Drag the Actor Blueprint “character_BP” into the scene.
18. Under Place Actors(top-left of Unreal Editor) search for “Rokoko Receiver” and drag it into the scene. Set the Rokoko Port Number as 14045, in the Details Panel.
19. Go to Window>Live Link and then Source>Rokoko Studio Source>Studio.


**Setting up Rokoko studio for Studio Live** 
Open Rokoko Studio, open a scene and make sure your Smartsuit is connected and paired with your Profile. Click on Start Livestream, navigate to Unreal Engine and click on the cogwheel. Make sure the port number is 14045 and enable the Livestream.

If you want to show the Rokoko Studio UI inside Unreal Engine In the content browser, click on View Options and enable Show Engine Content. 
Search for “Smartsuit Content” folder>Widgets>RokokoUIController and drag it into the scene.

**Show the Rokoko Studio UI inside Unreal Engine**
In the content browser, click on **View Options** and enable **Show Plugins Content.** Then in the content view find **Widgets** under **Smartsuit Content**, and drag it into the scene. This will enable the UI when streaming from Rokoko Studio.

Inside Unreal Engine click **Play** and the suit and gloves should be setup with Studio Live, from Rokoko Studio.

## Issues

File a bug in [GitHub Issues](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/issues)

## License

Copyright (c) Rokoko Electronics ApS. All rights reserved.

Licensed under the [GNU GPLv3](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/blob/master/LICENSE.md) License.
