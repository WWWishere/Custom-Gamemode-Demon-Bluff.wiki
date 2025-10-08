* Requires Nightly Builds of Melonloader.

To create a Custom Role, you first need the basic structure of a Melonloader Mod.

**Main.cs**
```
using MelonLoader;
using MyDBMod;
using UnityEngine;

[assembly: MelonInfo(typeof(Main), "MyDBMod", "1.0", "Author Name")]
[assembly: MelonGame("UmiArt", "Demon Bluff")]

namespace MyDBMod;

public class Main : MelonMod
{
    public override void OnInitializeMelon()
    {
    }
    public override void OnLateInitializeMelon()
    {
    }
    public override void OnUpdate()
    {
    }
}
```

## Creating a file for your custom Role

In your mod's workspace, create a file for you custom role. Your custom role class should inherit from the `Role` class.

**MyCustomRole.cs**
```
using MelonLoader;

namespace MyDBMod;

public class MyCustomRole : Role
{
}
```

Since `Role` is an Il2Cpp class, you need to use `ClassInjector` in order to register your class into the Il2Cpp Runtime. Otherwise, the game will simply ignore your class, and treat it as the same as the inherited class instead.

There are 3 main steps to this, first you need the `RegisterTypeInIl2Cpp` header on your class declaration. Then you need to add two constructors to your class. Finally, you'll need to run `ClassInjector.RegisterTypeInIl2Cpp` in your `Main` class.

**MyCustomRole.cs**
```
using Il2CppInterop.Runtime.Injection;
using Il2CppInterop.Runtime.InteropTypes;
using MelonLoader;
using System;

namespace MyDBMod;
[RegisterTypeInIl2Cpp]
public class MyCustomRole : Role
{
    public MyCustomRole() : base(ClassInjector.DerivedConstructorPointer<MyCustomRole>())
    {
        ClassInjector.DerivedConstructorBody((Il2CppObjectBase)this);
    }
    public MyCustomRole(IntPtr ptr) : base(ptr)
    {

    }
}
```

**Main.cs**
```
using Il2CppInterop.Runtime.Injection;

public override void OnInitializeMelon()
{
    ClassInjector.RegisterTypeInIl2Cpp<MyCustomRole>();
}
```

## Adding methods to MyCustomRole

The `Role` class has various methods that are used during Character interactions. The following list shows the use of each method.

v0.380b

`abstract string Description { get }` - Get a String containing a Description of the Role (This string value is not very important, and almost never shows up in game.)

`abstract ActedInfo GetInfo(Character charRef)` - The info the character gives.

`abstract ActedInfo GetBluffInfo(Character charRef)` - The info the character gives when lying.

`void Act(ETriggerPhase trigger, Character charRef)` - Triggers during various phases of the game when the Character is not lying. Can use the field `trigger` to specify the phase that you want your function to run.

`void BluffAct(ETriggerPhase trigger, Character charRef)` - Triggers during various phases of the game when the Character is lying.

`CharacterData GetBluffIfAble(Character charRef)` - The Role that the Character disguises as, `null` means no disguise.

There are some classes that may be important to understand as well.

`ActedInfo` - The information that a Character gives you. The constructor has two fields, `desc` which is the text, and `characters` which is a list of the characters the info is targeted towards.

`Character` - The cards that appear on the game board. The `charRef` field in the list of functions refers to a character with your custom role.

An Example Custom role using these functions:

**MyCustomRole.cs**
```
public class MyCustomRole : Role
{
    public override string Description
    {
        get
        {
            return "This is a cool role!";
        }
    }
    public override ActedInfo GetInfo(Character charRef)
    {
        ActedInfo actedInfo = new ActedInfo("Hello Demon Bluff!", null);
        return actedInfo;
    }
    public override ActedInfo GetBluffInfo(Character charRef)
    {
        ActedInfo actedInfo = new ActedInfo("Goodbye Demon Bluff!", null);
        return actedInfo;
    }
    public override void Act(ETriggerPhase trigger, Character charRef)
    {
        if (trigger == ETriggerPhase.Day)
        {
            this.onActed.Invoke(this.bcq(charRef));
        }
    }
    public override void BluffAct(ETriggerPhase trigger, Character charRef)
    {
        if (trigger == ETriggerPhase.Day)
        {
            this.onActed.Invoke(this.bcr(charRef));
        }
    }
    public override CharacterData? GetBluffIfAble(Character charRef)
    {
        return null;
    }
}
```

## Creating the CharacterData object

MyCustomRole is a class, but there are no actual variables that use the class. We need a `CharacterData` object that can hold `MyCustomRole` which will be created during runtime. There are a huge amount of fields to fill in for this class. Creating a CharacterData object will automatically put it into the Unity Resources.

**Main.cs**
```
public override void OnLateInitializeMelon()
{
    CharacterData myCharData = new CharacterData();
    myCharData.role = new MyCustomRole();
    myCharData.name = "Custom Character";
    myCharData.description = "This is a custom character!";
    myCharData.flavorText = "Has only every said two things, some suspect he can only say those two things.";
    myCharData.hints = "";
    myCharData.ifLies = "";
    myCharData.notes = "";
    myCharData.picking = false;
    myCharData.startingAlignment = EAlignment.Good;
    myCharData.type = ECharacterType.Villager;
    myCharData.abilityUsage = EAbilityUsage.Once;
    myCharData.bluffable = true;
    myCharData.characterId = "MyCustomRole_ID";
    myCharData.artBgColor = new Color(0.111f, 0.0833f, 0.1415f);
    myCharData.cardBgColor = new Color(0.26f, 0.1519f, 0.3396f);
    myCharData.cardBorderColor = new Color(0.7133f, 0.339f, 0.8679f);
    myCharData.color = new Color(1f, 0.935f, 0.7302f);
}
```

The following fields are not defined here, but still important:

`art_cute` - the art for the card.

`backgroundArt` - the Sprite used in the background of the card.

Now, the CharacterData can be found inside this list:

**Main.cs**
```
public CharacterData[] allDatas = Array.Empty<CharacterData>();
public override void OnUpdate()
{
    if (allDatas.Length == 0)
    {
        var loadedCharList = Resources.FindObjectsOfTypeAll(Il2CppType.Of<CharacterData>());
        if (loadedCharList != null)
        {
            allDatas = new CharacterData[loadedCharList.Length];
            for (int i = 0; i < loadedCharList.Length; i++)
            {
                allDatas[i] = loadedCharList[i]!.Cast<CharacterData>();
            }
        }
    }
} 
```

## Adding your custom role to the pool.

The character pool for a certain game mode is determined through an AscensionsData object. The field AscensionsData.possibleScriptsData includes an array of CustomScriptData objects, which together hold the entire pool of characters that can be picked for that game mode.

The following can be used to add roles to the pool in Endless Mode.

**Main.cs**
```
public override void OnLateInitializeMelon()
{
    CharacterData myCustomVillagerData; // assume this is a complete CharacterData with Villager type
    CharacterData myCustomOutcastData;
    CharacterData myCustomMinionData;
    CharacterData myCustomDemonData;
    AscensionsData advancedAscension = ProjectContext.Instance.gameData.advancedAscension;
    foreach (CustomScriptData scriptData in advancedAscension.possibleScriptsData)
    {
        ScriptInfo script = scriptData.scriptInfo;
        addRole(script.startingTownsfolks, myCustomVillagerData);
        addRole(script.startingOutsiders, myCustomOutcastData);
        addRole(script.startingMinions, myCustomMinionData);
    }
    addDemonRole(advancedAscension, myCustomDemonData, "Baa_Difficult", "myCustomDemon_Difficult");
}

public void addRole(Il2CppSystem.Collections.Generic.List<CharacterData> list, CharacterData data)
{
    if (list.Contains(data))
    {
        return;
    }
    list.Add(data);
}

// By the vanilla rule of one demon per village.
public void addDemonRole(AscensionsData ascensionsData, CharacterData data, string scriptName, string newScriptName)
{
    foreach (CustomScriptData scriptData in ascensionsData.possibleScriptsData)
    {
        if (scriptData.name == scriptName)
        {
            CustomScriptData newScriptData = GameObject.Instantiate(scriptData);
            newScriptData.name = newScriptName;
            ScriptInfo newScript = new ScriptInfo();
            ScriptInfo script = scriptData.scriptInfo;
            newScriptData.scriptInfo = newScript;
            newScript.startingTownsfolks = script.startingTownsfolks;
            newScript.startingOutsiders = script.startingOutsiders;
            newScript.startingMinions = script.startingMinions;
            newScript.characterCounts = script.characterCounts;
            newScript.startingDemons = new Il2CppSystem.Collections.Generic.List<CharacterData>();
            newScript.startingDemons.Add(data);
            int len = ascensionsData.possibleScriptsData.Length;
            CustomScriptData[] newPSD = new CustomScriptData[len + 1];
            for (int i = 0; i < len; i++)
            {
                newPSD[i] = advancedAscension.possibleScriptsData[i];
            }
            newPSD[len] = newScriptData;
            ascensionsData.possibleScriptsData = newPSD;
            return;
        }
    }
}
```


