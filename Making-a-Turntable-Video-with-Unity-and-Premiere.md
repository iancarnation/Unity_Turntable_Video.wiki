If you do not already have the project files, [Click Here](https://github.com/iancarnation/Unity_Turntable_Video/archive/master.zip) to download them.   

If you have an existing project you'd like to add capture functionality to, the project's assets have been packaged into the 'SuperTurntableFunTimeCapture' Unity package file located in the root directory of the download.

##Unity Set-Up and Image Sequence Rendering##

To open the Unity project, run Unity, click **Open Other** and select the **SequenceCapture** folder within the **UnityTurntableVideo** directory. Once the project is open, make sure our scene is loaded by double-clicking the **SuperTurntableFunTime** scene file located in the **Assets** directory, found in the **Project** panel (bottom left).

Import your model by copying it to the Assets directory within the Unity project's directory. In the Project panel, locate your model and drag it on top of the **Turntable** object in the **Hierarchy** panel. Now your model is in the scene as a child of the Turntable object. You'll notice there is another child as well, named **TurntableSubject**. This is the multicolored cube in the scene, go ahead and delete it now so it's not competing with your model for attention (you know how children get sometimes).

[[images/drag_to_hierarchy.gif]]

Ensure your model is selected in the Hierarchy, then navigate to the **Inspector** panel and locate the **Transform** component. Set the **Position** value to `[0,0,0]`.

[[images/move_to_origin.gif]]

If you cannot see your model, it is probably a little eensy baby because the measurement units in your modeling software differ from Unity's. You should be familiar with how to change this setting because in production, all the art should be made at a consistent scale. If you want the quick fix, however, you can change the **Import Settings** for the model in Unity to scale it up. If you can see your model just fine, you can skip this step.

Select your model in the Project panel, then within the Inspector panel, set the **Scale Factor** value to `100` and click **Apply** at the bottom of the Import Settings section. It should be plenty big now, but try `1000` if it's still too small.

[[images/set_import_scale.gif]]

You may need to adjust your camera position at this point. Select the **Main Camera** object in the Hierarchy, then be sure you can see the **Game** panel (its tab is probably right next to the Scene tab in the center panel). In the Inspector, hover the mouse over the **Z** in the **Position** section of the Transform component. You should see two little arrows on either side of the cursor. Click and drag to the left or right to dolly the camera backwards or forwards until your model is framed tastefully.
If the dolly isn't quite doing enough for you, check out [this quick tip from Unity](https://unity3d.com/learn/tutorials/modules/beginner/tips/movecamera) for setting a Camera's position.

[[images/adjust_camera.gif]]

Save your scene with **File->Save Scene**, then press the play button up top to preview the rotation. 
While it is playing, you may adjust the rotation speed by selecting the Turntable object in the Hierarchy, then in the Inspector, adjust the **Rotation Amount** value in the **Rotate Around Y** script component by editing the number manually, or click-dragging left and right on the Rotation Amount text.

[[images/adjust_rotation.gif]]

Remember your Rotation Amount value or copy it to the clipboard, then press the play button again to stop the program. The value will have returned to its original number because Unity does not store values that are changed during play mode. Enter or paste in your desired value then save your scene again.

[[images/save_value.gif]]

Before rendering, you need to ensure that the proper resolution is set. The menu for this is at the top left of the Game panel. You'll want to use a fixed "Standalone" resolution so you can specifically set the output resolution of your images. The **Standalone (1024x768)** preset is probably fine, but you can make a new one by clicking the **+** button at the bottom of that resolution drop-down menu if desired.

Once that is set, ensure the **Maximize on Play** option is highlighted on the top right of the Game panel. This tells Unity to render the game at your full resolution, instead of scaling it down to fit among all the other panels in the workspace (this also assumes that your Unity window is large enough itself - **make sure Unity is full-screen**)

[[images/set_resolution.gif]]

Now to render your image sequence:
- Press the play button
- Press the Space Bar to begin capturing
- Press Space again to stop capturing

You may see the rotation slow down while capturing - don't panic! We are simply slowing things down so we have enough time between frames to save each image.
- You can continue to start and stop new sequence captures if you like, perhaps with different speed values.
- Sequences will be stored in folders named *CapturedSequence* within your Unity project directory.
- If you record multiple times, folder will be named **CapturedSequence_1** **..Sequence_2** and so on.

[[images/capture.gif]]

##Converting an Image Sequence to Video using Premiere##
Open Premiere and create a new project. In the New Project settings, give it a **Name** and **Browse** to your preferred **Location** to store the project. Don't worry about any of those other settings.

In the upper menu, go to **File->Import** and navigate to your **CapturedSequence** folder. Select the first image of the sequence (the one with the lowest number). Make sure the **Image Sequence** box below is check-marked then click **Open**.

[[images/load_sequence.gif]]

In the **Project** panel (lower left) you should see your image sequence as one item, named after the first file of the image sequence (you may rename it to something more sensible at this point). Right-click the item and select **Modify->Interpret Footage**. This opens the **Modify Clip** window.  
In the **Frame Rate** section, select **Assume this frame rate** and set it to `24` (this is the default value in the capture script on the camera in Unity). Click **OK**. Now Premiere is interpreting our clip at the same frame rate we rendered our captures in Unity.

[[images/interpret_footage.gif]]

Right-click the item again and select **New Sequence From Clip**. Now you have a Premiere "Sequence" that matches the format/size of your image sequence. With the **Sequence** panel selected (the area with the timeline on the right side of the lower half), you can preview your video by pressing Space or pressing the play button in the preview window above.

[[images/new_prem_sequence.gif]]

Assuming you don't need to do any more editing, go to **File->Export->Media**. In the **Export Settings**, select the **Format** for your video (H.264 is standard for web). You may select a **Preset** as well if you are targeting a specific device or web player. Click the **Output Name** to set the file name and save location. Once that is set, click the **Export** button at the bottom. Once it's done you'll return to the main Premiere window.
- Remember to save your Premiere project!
- Note, if you end up making more carousel videos, I would recommend using the same Premiere project and just making new sequences as you go. That way you don't end up with a bunch of Premiere project files lying around. Also, if you want to make a reel later, you'll have all your turntables in one place ready to go!







