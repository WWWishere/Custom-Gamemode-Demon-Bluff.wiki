* Requires Nightly Builds of Melonloader.

To create a Custom Role, you first need the basic structure of a Melonloader Mod.

### Main.cs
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

### MyCustomRole.cs
```
using MelonLoader;

namespace MyDBMod;

public class MyCustomRole : Role
{
}
```

Since `Role` is an Il2Cpp class, you need to use `ClassInjector` in order to register your class into the Il2Cpp Runtime. Otherwise, the game will simply ignore your class, and treat it as the same as the inherited class instead.

There are 3 main steps to this, first you need the `RegisterTypeInIl2Cpp` header on your class declaration. Then you need to add two constructors to your class. Finally, you'll need to run `ClassInjector.RegisterTypeInIl2Cpp` in your `Main` class.

### MyCustomRole.cs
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

### Main.cs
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

`abstract ActedInfo bcq(Character charRef)` - The info the character gives.

`abstract ActedInfo bcr(Character charRef)` - The info the character gives when lying.

`void bcs(ETriggerPhase trigger, Character charRef)` - Triggers during various phases of the game when the Character is not lying. Can use the field `trigger` to specify the phase that you want your function to run.

`void bcx(ETriggerPhase trigger, Character charRef)` - Triggers during various phases of the game when the Character is lying.

There are some classes that may be important to understand as well.

`ActedInfo` - The information that a Character gives you. The constructor has two fields, `desc` which is the text, and `characters` which is a list of the characters the info is targeted towards.

`Character` - The cards that appear on the game board. The `charRef` field in the list of functions refers to a character with your custom role.

An Example Custom role using these functions:

### MyCustomRole.cs
```
public class MyCustomRole : Role
{
    
}
```