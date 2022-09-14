# Welcome to the boom-tools wiki!

## Options manager - detailed guide:

This is a step by step guide on using the Options Manager, refer to it in case something is not clear while working with it.



***



## START SCENE

Open Scene "Character builder" to start character randomization for boombox.

In the scene hierarchy select _BoomTools to start the process:

<img src="https://user-images.githubusercontent.com/1117257/190048970-52fd97e4-4aea-4c0c-8317-9b512d65fa27.png" alt="img" width="500"/>

Once selected you will see the options manager to the right in the Inspector view.

Clicking Go to DNAManager will take you to a full overview of the final exporter, Use this Option at the end.

Notice most of the options are grayed out, this is simply to prevent on getting lost in the manager. For a correct setup you must first add the main models, then add options, then choose what happens to selected options, and finally add additional rules.

<img src="https://user-images.githubusercontent.com/1117257/190049153-e58499ca-48ee-4d03-9c3a-93b4d09073b2.png" alt="img" width="400"/>





***




## MAIN MODELS

_Main Models are defined as your main skinned mesh humanoid characters in the scene, they will be treated as the base of your export._

To start editing go to Main Models. In this section we will be selecting all the models that have correct humanoid avatar setup, Once cliked the button select edit to start adding humanoid models.

<img src="https://user-images.githubusercontent.com/1117257/190049548-1b201c9f-4133-409c-941f-97bcd21468dd.png" alt="img" width="400"/>

You will enter “EDIT MODE”,  In this mode you will be able to select models without losing focus on the manager, this helps to add multiple models at once, make sure too click "Finish Editing" to exit this mode.

<img src="https://user-images.githubusercontent.com/1117257/190049819-d4101201-e267-42b3-ac3f-24cae897c7be.png" alt="img" width="400"/>

Now, select the character models from the scene and click “add selected”. 

This will add all the selected  models to the manager as possible options.

First value is the object selected, Second value is the name of the trait (more useful when multiple options are selected), third value is the weight of selection (how often is this value to compared to others), and finally the x button is to remove this element.

<img src="https://user-images.githubusercontent.com/1117257/190050412-d516a6f9-445c-4090-9536-4ec5bb7eb5eb.png" alt="img" width="400"/>

Add blendshape button will create a “blendshape search” for every option added. If the any of the options contains a blendshape with the name provided in the text container, it will map it to vrm’s preset blendshape.

<img src="https://user-images.githubusercontent.com/1117257/190050693-393ea599-bf90-4e86-837f-6e888e7659c5.png" alt="img" width="400"/>

Lets add an additional model...

An error is marked in this option... exports for vrm, require to have an animator, with a valid humanoid avatar to work, Options manager do an internal check to detect if something will not work when exporting, sometimes you have do a manual fix, but most of the times this errors can be corrected automatically by clicking fix, or try quick fix (fix all options).

<img src="https://user-images.githubusercontent.com/1117257/190051588-90d1c7f6-1657-43ce-8c3b-8ae34a5560cd.png" alt="img" width="400"/>

Once Corrected, options manager should not be displaying any red text message. 

Adding more than one value in the options will let you change the name of the trait for the final json exported file, in this case we set it as body, so out final json might come as either of the 2 options in the following way:

<img src="https://user-images.githubusercontent.com/1117257/190051729-f2e00d70-45bb-4c13-9760-f11360a1e00f.png" alt="img" width="400"/>

<img src="https://user-images.githubusercontent.com/1117257/190051741-df6d5c8a-1ecf-480f-9336-b95cdb6f3231.png" alt="img" width="200"/>

<img src="https://user-images.githubusercontent.com/1117257/190051749-e0b4670c-5b8d-4755-a419-d65172d45117.png" alt="img" width="200"/>

Once Everything is setup correctly click on finish editing, this will display all the added options in either red color (something needs to be fixed) or green color (everything is correct)

<img src="https://user-images.githubusercontent.com/1117257/190052406-034f61af-1bf5-4648-95ce-b43208aa3b5a.png" alt="img" width="400"/>

Going back to manager will now have the options button enabled, you can start editing the options for your added models now

<img src="https://user-images.githubusercontent.com/1117257/190052419-72fb9117-760d-482c-b214-ff4293a81980.png" alt="img" width="400"/>





***





## OPTIONS

_Options are just lists of all the options that the program can choose from, but no action happens here._

To start, just type a name to identify the option and hit the button type you wish to create the options for.

     1-	Gameobject: choose from gameObjects in scene hierarchy.
     2-	Textrures: Select Textures from project files textures.
     3-	Materials: Selecte Materials from project file materials.

Choose wisely the option you require, as you may not choose a different type of object in each group.

<img src="https://user-images.githubusercontent.com/1117257/190053480-b036f8cb-bd59-4470-a689-3f18a0da6c71.png" alt="img" width="400"/>

Buttons will become enabled once you type the options name.

<img src="https://user-images.githubusercontent.com/1117257/190053744-4262a3a9-2988-4236-845c-e74530482e47.png" alt="img" width="400"/>

### GAME OBJECTS OPTIONS

Clicking GameObjects in this case will create a new set of options called “Beaks”

Notice that when created, the name will be red and the Options value says ‘0’, red means it sstill needs to be edited to have it working correctly.

Clicking on view, will let us edit end preview the options for the this current set:

<img src="https://user-images.githubusercontent.com/1117257/190053784-e6d2f751-c0e3-41c2-beef-7d5f56c20394.png" alt="img" width="400"/>

When first time editing, everything will look empty, go ahead and click edit to start adding options same as before.

<img src="https://user-images.githubusercontent.com/1117257/190053812-0bf49d96-ac13-486d-8893-02b8224e5e67.png" alt="img" width="400"/>

Just like before, we enter "edit mode", meaning we wont loose focus on the Inspector option manager editor, select the gameobjects in your scene and click add selected.

<img src="https://user-images.githubusercontent.com/1117257/190053878-795a0231-b7ad-49a0-b3e0-3e44dbc4b2e3.png" alt="img" width="400"/>

In this case we added 3 options of beaks, and we have 4 info columns:

     1-	Selected gameObjects
     2-	Read/write enabled on the selected gameObject source model
     3-	Trait Name: The name that will be added in the json when the options I chosen
     4-	Wight: how regular is this option to be chose.

Second column just detects if your model has read/write enabled when imported or not, VRM requires that all exported models have this option turned on. Most of the times this will be as easy to fix as clicking the fix button.

<img src="https://user-images.githubusercontent.com/1117257/190053931-f3093ef5-cbf9-482e-bbc1-9c9a748fa371.png" alt="img" width="400"/>

But sometimes you will need to go to the source model in the project folder and manually set your models to be “read write enabled”.

<img src="https://user-images.githubusercontent.com/1117257/190054061-17a1870b-00b1-4b7b-a6dc-dc2e8e1fd61e.png" alt="img" width="400"/>

After clicking Fix, or setting manually to read/write enabled, everything should be looking now correctly

Now there is another button called “Enable reparenting”, clicking this button will allow you to choose the new parent PER object of the target option. 

This name must match a name from the bones of the main character chosen in step 1 (main character) . 

In the case of the beaks, since all the beaks will be added to the head bone, it is not necessary to set it up here (we will set it up later in the actions menu), this is only meant in case options can be parented to different bones.

Note: you may also leave blank options if one of the options is not required to be parented to a specific bone.

<img src="https://user-images.githubusercontent.com/1117257/190054189-f1214bbe-d010-4f39-b9c3-b699b84e2cd5.png" alt="img" width="400"/>

Clicking filters will help you find options with filter options, this wont remove any option, and is helpful when there are a lot of options in a single set of options.

<img src="https://user-images.githubusercontent.com/1117257/190054225-d6ed90a4-9acf-45f1-a3dc-4e8904532b9d.png" alt="img" width="400"/>

Once editing is finished, you can go back and check for everything working right, in our case it is.

<img src="https://user-images.githubusercontent.com/1117257/190054256-f7f2a139-16fc-4727-9baf-8383163096eb.png" alt="img" width="400"/>

And going “back to main options”, everything should be looking good too:

<img src="https://user-images.githubusercontent.com/1117257/190054279-b6de7a28-63a5-43c7-b16c-3a1c2701e099.png" alt="img" width="400"/>


### TEXTURES OPTIONS

Same as before, add an input to the text field and hit the Textures button, you now have a new set of textures that will have textures as options.

<img src="https://user-images.githubusercontent.com/1117257/190054419-c83e1a5a-7198-4679-9d45-5f0f58e0499e.png" alt="img" width="400"/>

Clicking view:

<img src="https://user-images.githubusercontent.com/1117257/190054458-313b4862-8193-4b72-b470-e80cd3d31f89.png" alt="img" width="400"/>

Clicking edit:

<img src="https://user-images.githubusercontent.com/1117257/190054476-ef373644-5aea-4df9-83c3-84ad2d9868ea.png" alt="img" width="400"/>

For Textures we are required to select in project folder the desired textures and click add.

<img src="https://user-images.githubusercontent.com/1117257/190054531-6dfd8763-71eb-43c9-a275-ede1aa7471fc.png" alt="img" width="400"/>

Doing so will add all the selected options:

In Texture Options we have 3 main info columns:

     1-	Texture: target selected texture.
     2-	Trait name: the name to be exported in the json file
     3-	Weight: how often can this option be chosen.

Also clicking “Enable Metallic” or “Enable Smoothness” will trigger additional options:

     1-	Metal: change the material metalness (0 non metallic, 1 full metallic)
     2-	Smooth: change the material smoothness (0 rough, 1 smooth)

<img src="https://user-images.githubusercontent.com/1117257/190054662-ed1a48fc-9566-4f8e-be8c-6c6f4fc427cf.png" alt="img" width="400"/>

Finish editing:

<img src="https://user-images.githubusercontent.com/1117257/190054692-4d32539c-415f-437b-a104-a6133f185f14.png" alt="img" width="400"/>

And go back to main options, Everything should be looking correct now.

<img src="https://user-images.githubusercontent.com/1117257/190054728-b3de63b4-a731-48e6-9153-d50373a39c15.png" alt="img" width="400"/>

### MATERIAL OPTIONS

Same: add input and create a new material options set:

<img src="https://user-images.githubusercontent.com/1117257/190054992-2c01000a-4c06-4665-8258-42b9ede6a3fb.png" alt="img" width="400"/>

Click on view:

<img src="https://user-images.githubusercontent.com/1117257/190055011-bf15cf3e-a681-4bfe-a7c8-6b011f25eb95.png" alt="img" width="400"/>

Click on edit:

<img src="https://user-images.githubusercontent.com/1117257/190055035-501b4cdf-cb1b-4e1a-9e61-d22d938f3649.png" alt="img" width="400"/>

Same like textures we are just required to select materials from project materials and hit add button.

<img src="https://user-images.githubusercontent.com/1117257/190055048-cf9c95c9-1f89-485d-ab5c-80339956d5a6.png" alt="img" width="400"/>

Materials, different from textures, will only require the target material object, the trait name, and the weight.

Once finish adding just click finish to go back.

<img src="https://user-images.githubusercontent.com/1117257/190055069-cc93492f-a503-4fd6-a7ed-1a37e7f96f43.png" alt="img" width="400"/>

And then back top options again, everything should be on green now

<img src="https://user-images.githubusercontent.com/1117257/190055080-72493669-b3c5-4132-af96-e35aad7001ff.png" alt="img" width="400"/>

End options sections

We’ve setup one of each, but it is not necessary to have one of each every time, sometimes we wont be using materials, some other textures or gameObject, but we do require at least 1 option of any to proceed to the next step.





***





## ACTIONS

_Actions are defined as what happen to the options provided in the step before._ 

Click on Actions button to start adding custom actions.

<img src="https://user-images.githubusercontent.com/1117257/190055408-7ed1c03e-c729-42df-8a40-a617301585f1.png" alt="img" width="400"/>

To create a new “Action”, we must set an identifier name (a name we will identify this action with) and the Trait Name: the name of this option, similar to main character setup, were adding more than 1 value displayed the trait name, this will be the json trait option name.

<img src="https://user-images.githubusercontent.com/1117257/190055417-a66d1663-066d-475e-8d66-d7efb216b61f.png" alt="img" width="400"/>

To enable the buttons below we must set the value on each input boxes:

<img src="https://user-images.githubusercontent.com/1117257/190055433-f1cbdf1c-c492-4fc3-93d8-bac88fe3f461.png" alt="img" width="400"/>

### DISPLAY CHOSEN OBJECT

Setting to display chosen object will create our new action, this action will display only the selected object of the chosen options and turn off all other options, when first creating this action the setup is still required to indicate which is the target options set that will choose from.

<img src="https://user-images.githubusercontent.com/1117257/190055501-1a8931bc-f0aa-43dc-88be-e0e81f592066.png" alt="img" width="400"/>

Clicking Edit Button in our new action will bring us the options:

<img src="https://user-images.githubusercontent.com/1117257/190055513-92850212-2c22-415c-a966-3091dead7427.png" alt="img" width="400"/>

Target options Popup:

This popup will let us choose ONLY from options of type “GameObject”, set from the previous step

<img src="https://user-images.githubusercontent.com/1117257/190055539-fc7f2f57-7811-4f5f-91fc-32b294def15a.png" alt="img" width="400"/>


**Trait Name:**

We can change the trait name that we set up at the beginning if required.

**Parent Name:**

For the chosen option, are we reparenting to a specific bone (this will apply for ALL options, if required per object, it should be set from the gameobjects options)

**Enable Reparent skin bones to VMR:**

When having GameObjects with skinned mesh renderer and bones (clothes for example), we can turn on this option, and it will reparent the bones of the selected option, to the bones of the main character option that was chosen. It is important that they share the SAME BONE NAME, as this process is based on the naming convention of the models.

**Add Blendshape Identifier:**

This final Option is similar to the Main characters, for the selected option, if it has blendshapes, map it to the presets of vrm by name.

<img src="https://user-images.githubusercontent.com/1117257/190055955-ddae2fe3-6ca9-473d-a45b-c95f1cf7fdc8.png" alt="img" width="400"/>

When finish, go back to the action manager to check everything is working correctly, It should be displayed green.

### SET TEXTURE TO MATERIAL:

This action will change the texture of an existing material, it can also change the metallic and smoothness of that material if chosen option set includes that description.

<img src="https://user-images.githubusercontent.com/1117257/190056014-dbd6cd95-832d-4ba6-b94a-072db9bb9fd0.png" alt="img" width="400"/>

Clicking Edit:

<img src="https://user-images.githubusercontent.com/1117257/190056034-5a718f4a-ac42-42dd-96b3-eff62b36eaf0.png" alt="img" width="400"/>

**Target Options Popup:**

An option of type “Texture”, must be chosen in target options.

**Trait Name:**

The name of this trait.

**Target renderer:**

Differently to gameobject display action, in this case, at least one target renderer is required for this action to work, the target object with mesh renderer should be dragged here for the program to know where the chosen texture option will be applied to.

<img src="https://user-images.githubusercontent.com/1117257/190056225-30830d24-568a-4e5f-8853-96c7d64e5edb.png" alt="img" width="400"/>

### SET MATERIAL TO MODEL

Set the Identifier name, the trait name and click set texture to material to start working with the last type of action:

<img src="https://user-images.githubusercontent.com/1117257/190056378-26e40222-b826-408d-95a6-253d60ae0c16.png" alt="img" width="400"/>

Set material to model is very similar to set texture to material, but it requires a material option in atget option set to work.

Just like texture, it also requires the target mesh renderer to work properly

<img src="https://user-images.githubusercontent.com/1117257/190056403-74c68ab3-2bb7-47ea-8f74-581b154617cb.png" alt="img" width="400"/>

We’re ready for the last set of options, super rules, Everything should be looking correct now.

<img src="https://user-images.githubusercontent.com/1117257/190056450-ca6fb5bd-4546-4008-a747-02e47e6d3e37.png" alt="img" width="400"/>




***




## RULES

_Rules can be defined as “modify certain action in case options are selected”_

<img src="https://user-images.githubusercontent.com/1117257/190057106-ee098cce-7b74-4bda-b3f7-9fef38d0c20d.png" alt="img" width="400"/>

To setup a new rule simply add the name and click add new rule.

<img src="https://user-images.githubusercontent.com/1117257/190057139-4aa12038-c82e-4d2a-aa6c-bd703f6cb165.png" alt="img" width="400"/>

<img src="https://user-images.githubusercontent.com/1117257/190057146-e9531c3b-b3a2-42b3-bf31-7cbf0b5ad6a7.png" alt="img" width="400"/>

Clicking choose main character, the rule will be watching for the main character options, if there is another option to be required to be watched, use target Action instead.

<img src="https://user-images.githubusercontent.com/1117257/190057260-94c53dc9-63f1-4e25-8c86-5523751d7a80.png" alt="img" width="400"/>

Once an action is selected, the options will grow to fine tune, First of all Select an Object (or more than one) from the options of this action.

<img src="https://user-images.githubusercontent.com/1117257/190057276-f70cbe3e-93c0-4bd1-b976-fd037096245d.png" alt="img" width="400"/>

<img src="https://user-images.githubusercontent.com/1117257/190057282-b1dd108e-dfd8-4714-90cb-d0aad12c367c.png" alt="img" width="400"/>

Once an object option is added, you can no longer change the target action (unless you delete all added objects) 

<img src="https://user-images.githubusercontent.com/1117257/190057289-8f3dd3e9-b2d4-468b-a34a-f835a9175021.png" alt="img" width="400"/>

If any of the options you selected is chosen (or not chosen), you can a target action or multiple target actions will be disabled.

<img src="https://user-images.githubusercontent.com/1117257/190057309-f9d938a3-72b7-41c5-b33d-5445d972634e.png" alt="img" width="400"/>

Disabling an action it means its not going apply any option for that specific action.

When all this setup is done, the rule should be working correctly now:

<img src="https://user-images.githubusercontent.com/1117257/190057359-840c216e-b1a1-4c17-b3d3-c82bab9e6bbd.png" alt="img" width="400"/>

Options Manager setup is completed!!




