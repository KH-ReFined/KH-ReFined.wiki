_This guide will show you how to compile the games from the source, in case you want to make edits to it in one way or another, or just don't want to work with patches._

The guide consists of a few steps to show you how to interact with the files given:

1. Working with Reproduce.asm
2. Preparing DiscordRPC
3. Working with Properties.spy
4. Injecting the Libraries
5. Injecting the Code

## Working with Reproduce.asm

If ``Reproduce.asm`` is present in the source, you must first make all the changes it tells you to do.  
  
If your game version is pre-patch, you must follow the entries that say ``VERSION 0.0``, if it's post-patch, then you must follow those that say ``VERSION 0.1``. This statement may be updated should there be more patches by Square Enix.

The format for each entry of Reproduce.asm is given below:  
`` @ [Offset] => [Source Array] to [Replacement Array]``

Example:  
``
@ 0x16C199 => [89 0D 2D FD 1C 02] to [90 90 90 90 90 90]
``

Basically, open the EXE in HxD and navigate to the ``Offset``, at that exact offset you should see the pattern stated in ``Source Array``, like so:  
![](https://i.imgur.com/btGi7Jo.png)

If you do not, report this with an Issue. If you do, overwrite the bytes at that offset with the ``Replacement Array`` using Ctrl+B. You should see this, following the example:  
![](https://i.imgur.com/LePQcMv.png)

Save the EXE file after comitting all of the changes. This is the EXE that we will work with in dnSpy.

## Preparing DiscordRPC

Firstly, either download or compile [DiscordRPC by Lachee](https://github.com/Lachee/discord-rpc-csharp). Then download [ILMergeGUI](https://drive.google.com/file/d/1uDR8SNPv1DWbST6_xdsD-avAzxLhdg7u/view?usp=sharing) and extract it somewhere.

After that, open up ILMergeGUI and drag both ``DiscordRPC.dll`` and ``Newtonsoft.Json.dll`` into it. Check the box right next to ``DiscordRPC.dll`` and then click on the ``Merge`` button! It should look like this before clicking ``Merge``:  
![](https://i.imgur.com/6NmPjw6.png)

It will ask you to declare a name for it, type in ``DiscordRPC.Merged.dll`` and save.

DiscordRPC is now ready for injection that will be happening in Step 4!

## Working with Properties.spy

If ``Properties.spy`` is present in the source, you must first make all the changes it tells you to do before proceeding further.

The format for each entry of Reproduce.asm is given below:  
`` [Field Name] => [Property Name] from [Change From] to [Change To]``

Example:  
``AxaFormBase.BaseSimpleForm.createInstance => [Access] from [public] to [private]``

Open the EXE you have edited according to ``Reproduce.asm`` with dnSpy.

Then navigate to that field like so:  
![](https://i.imgur.com/pEjKa5a.png)

Then right click said field and choose ``Edit Field...`` if it's a field, or ``Edit Method...`` if it's a method. At the prompted window, make the said change.

In the example, it tells us to change the ``Access`` property from ``protected`` to ``public``. So we do it like so:  
![](https://i.imgur.com/yeLIDd2.png)

Make all the changes, and save the EXE. Then go to ``File -> Reload All Assemblies`` if you overwrote it, or reopen the EXE if you did not before making the rest of the changes.

## Preparing for Octokit

NOTE: This is completely optional. If you do not want Octokit capabilities, kindly skip this part and do not inject anything in ReFixed/_COMMON other than the Hypervisor.

Before doing anything else, you will need to add the "AssemblyInformationalVersion" variable to the EXE. To do so, right click the EXE with dnSpy and do "Edit Assembly Attributes", then copy and paste ``[assembly: AssemblyInformationalVersion("1.0.0.0")]`` and change the version string to be either 1.0.0.0, 1.0.1.0, 1.0.0.2, or 1.0.1.2 depending on the features and the version of the EXE you are editing.

## Injecting the Libraries

This is really simple. Open the EXE with dnSpy, right click on it and choose ``Merge with Assembly...`` then choose the DLL in the prompted window. After injecting all of the libraries this way, save and reload.

That's it! Simple as that.

## Injecting the Code

When processing the files, you must care for two factors:
- Does the file already exist?
- Did we inject this before?

If the answer to question one is "No":
- Right click the EXE on dnSpy and choose ``Add Class (C#)...``
- Copy the entire file, and paste it in the shown window
- Click ``Compile``.

If any errors prompt up, fix them if you edited it. If you did not, make an issue about it or fix and PR it.

**NOTE:** Keep in mind that Variables.CS for the games may have some constants that you have to set for some versions or some features. Keep this in mind when injecting code.

If the answer to question one is "Yes":
- Find the file. Folders indicate parent namespaces and classes. For example, ``AxaFormBase/BaseSimpleForm/createInstance.cs`` corresponds to ``AxaFormBase.BaseSimpleForm.createInstance()``.
- Right click the file in dnSpy and choose ``Edit Class (C#)...`` if the file is a class, ``Edit Method (C#)...`` if the file is a method or a function.
- Delete all you see on the prompted window, copy the entire file from source, and paste it in that same box.
- Click ``Compile``.

**NOTE:** Whilst doing this to any function in ``AxaFormBase.BaseSimpleForm``, you will see an error state the following:  
``Invalid token "~" in class, struct, or interface member declaration.``

This is normal. Double click that error, it will take you to the deconstructor function. **Delete it.** When you compile, it will not actually delete it so it's fine to do this.
