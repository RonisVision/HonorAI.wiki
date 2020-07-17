This tutorial is meant to explain only necessary steps for creating your first working AI character.

## Step 1
Open character creation wizard by selecting from Unity's top toolbar RVHonorAI -> Open character creation wizard.

## Step 2
Assign model file(fbx, obj etc) to 'Character model' field. 

## Step 3
Press Create animtor controller and select path and name for it. It's good idea to store them in folder of your 3d model source file.
Most of other fields are optional and described in more details [here](https://github.com/RonisVision/HonorAI/wiki/Character-creation-wizard), don't worry about leaving them empty, you can change all character settings later.

## Step 4
Press 'Create' button. This will create your new character with all necessary components and put it in front of your camera in scene view.

## Step 5
Wizard will try to find transform with 'head' in name and assign it automatically to 'Head Transform' field in Character component.
If for some reason it's not set automatically, go ahead and assign head transform of your character to this field.

## Step 6
Now we need to assign animations. Select 'Animation' tab on your character component and unfold movement animations. 
If you want to use root motion, all of those will be necessary for character to move properly. Assign all appropriate animation clips to 'Clip' field for each animation type. Do the same for 'Dying animations' and 'Attacking animations'. 

## Step 7
Press update animator controller and if you want check 'Auto Update Animator Controller' checkbox - this will make sure that animator controller will be automatically synced with all changes to any of animations or their properties.
