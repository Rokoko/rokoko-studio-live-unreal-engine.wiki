<h1 align="center">Rokoko Studio Live Plugin for Unreal Engine</h1>
<p align="center">You can find README.MD for the version you are interested, in the code</p>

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

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/01-Before_1.png?raw=true) 

Studio Live supports up to a 4 finger joint setup: Metacarpal, Proximal, Medial and Distal finger joint.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/02-Before_2.png?raw=true) 

### Installing the plugin

1. Uninstall ANY previous Rokoko plugin that you may have installed manually. (It should be in C:\Program Files\Epic Games\UE_4.27\Engine\Plugins as “Smartsuit” folder, delete the file)

2. Install to your current engine version(4.26-4.27) the Rokoko Plugin from [Marketplace](https://unrealengine.com/marketplace/en-US/product/smartsuit-plugin)

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/03-Setup_2.png?raw=true) 

3. Launch a project. Go to Edit>Plugins and search for “Rokoko Studio Live'' and in that section make sure the “Enabled” checkbox is checked. Then, restart your project.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/04-Setup_3.png?raw=true) 



### Setting up the character (UE 4.26-4.27)

1. Import your character. A pop-up window will appear. Expand the “Mesh” tab and make sure “Use T0 as Ref Pose” and “Import Morph Targets” checkboxes are checked.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/05-CharacterSetup_1.png?raw=true) 

(In this documentation, we exported a free mocap as .fbx from Sample Project in Rokoko Studio and imported it without the Animation)

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/06-CharacterSetup_2.png?raw=true) 

2. Right click on your Skeletal Mesh and click Create>Anim Blueprint. Rename it to something like “character_AnimBP”
3. Open the “character_AnimBP” and in the anim graph create a “Rokoko Body Pose” and a “Rokoko Face Pose” node. Connect them as shown below. (The “Component to Local” node will appear automatically)
**Note: You can skip any step regarding the “Rokoko Face Pose”, if you want to livestream just the body/hands.**

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/07-CharacterSetup_3.png?raw=true) 

4. Create a variable, set it as “Name” and rename it something like “Rokoko Actor Name”.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/08-CharacterSetup_4A.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/09-CharacterSetup_4B.png?raw=true) 

5. Drag the “Rokoko Actor Name” variable into the graph, select “get Rokoko Actor name” and connect it to “Rokoko Body Pose” and “Rokoko Face Pose” inputs. Then, compile and save.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/10-CharacterSetup_5A.png?raw=true) 

6. In the content browser, right-click, create a Blueprint class, expand the “All Classes” tab and create a “RokokoBodyMapData” and “RokokoFaceMapData” blueprint. Name them something like “character_boneMap” and “character_faceMap”.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/11-CharacterSetup_6A.png?raw=true) 

7. Open the “character_boneMap” blueprint and write the names of the corresponding joints in the hierarchy. 

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/12-CharacterSetup_7A.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/13-CharacterSetup_7B.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/14-CharacterSetup_7C.png?raw=true) 

Compile and save the blueprint.(If you use the same joint naming on more characters you can reuse this asset).
8. Open the “character_faceMap” blueprint and write the names of the blendshape names you'd like to override(first, try not making any changes). (If you use the same blendshape names on more characters you can reuse this asset).  When done, compile and save.
9. Back in the “character_AnimBP” graph, create a variable, set it at “Rokoko Body Map Data” **as class reference** and name it something like “BodyMapRetargetAsset”. 

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/15-CharacterSetup_9A.png?raw=true) 

Compile and set its default value to the bone map you just created.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/16-CharacterSetup_9B.png?raw=true) 

10. Drag the “BodyMapRetargetAsset” variable to the graph, select “get BodyMapRetarget Asset” and connect it to the “Retarget Asset” input of “Rokoko Body Pose” node.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/17-CharacterSetup_10A.png?raw=true) 

11. Create one more variable, set it at “Rokoko Face Map Data” **as class reference** and name it something like “FaceMapRetargetAsset”. 

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/18-CharacterSetup_11A.png?raw=true) 

Compile and set its default value to the face map you just created.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/19-CharacterSetup_11B.png?raw=true) 

12. Drag the “FaceMapRetargetAsset” variable to the graph, select “get FaceMapRetarget Asset” and connect it to the “Retarget Asset” input of “Rokoko Face Pose” node.
13. Finally, your animation graph will look like this:

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/20-CharacterSetup_13.png?raw=true) 

Note: Ignore the warnings!!
14. Right-click on the content browser and create an “Actor” blueprint class. Name it something like “character_BP”. Open it and on-top left, click on Add Component and select skeletal mesh.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/21-CharacterSetup_14.png?raw=true) 

15. To this skeletal mesh, apply your character’s skeleton and the Animation Blueprint you just created. 

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/22-CharacterSetup_15.png?raw=true) 

Hit compile and save.
16. On the event graph of the “character_BP” drag the skeletal mesh to the graph. From its pin, drag and create a “Get Anim Instance” node. From its pin,drag and create a “Cast to character_AnimBP” node. From “Cast to character_AnimBP” blue pin drag and create a “Set Rokoko Actor Name”. Set the name as it is on your Actor Profile in Rokoko Studio. Connect the rest pins, Compile and Save the Blueprint.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/23-CharacterSetup_16.png?raw=true) 

17. Drag the Actor Blueprint “character_BP” into the scene.
18. Under Place Actors(top-left of Unreal Editor) search for “Rokoko Receiver” and drag it into the scene. Set the Rokoko Port Number as 14045, in the Details Panel.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/24-CharacterSetup_18A.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/25-CharacterSetup_18B.png?raw=true) 


## Setting up Rokoko studio for Studio Live
1. Open Rokoko Studio, open a scene and make sure your Smartsuit is connected and paired with your Profile. Click on Start Livestream, navigate to Unreal Engine and click on the cogwheel. Make sure the port number is 14045 and enable the Livestream.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/26-Live_1A.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/27-Live_1B.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/28-Live_1C.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/29-Live_1D.png?raw=true) 

2. In Unreal, go to Window>Live Link and then Source>Rokoko Studio Source>Studio.

![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/30-Live_2A.png?raw=true) 
![](https://github.com/Rokoko/rokoko-studio-live-unreal-engine/blob/master/Wiki/31-Live_2B.png?raw=true) 

Hit play and start Livestream!

## Issues

File a bug in [GitHub Issues](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/issues)

## License

Copyright (c) Rokoko Electronics ApS. All rights reserved.

Licensed under the [GNU GPLv3](https://github.com/RokokoElectronics/rokoko-studio-unreal-sample-project/blob/master/LICENSE.md) License.
