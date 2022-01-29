Table of Contents
---

- [Class namespaces](#class-namespaces)
- [Class organization](#class-organization)
- [Script Templates](#script-templates)
- [Namespace](#namespace)
- [All Public Functions Should Have A Summary](#all-public-functions-should-have-a-summary)
- [Foldout Groups](#foldout-groups)
- [Regions](#regions)
- [Variables accessible in the Editor](#variables-accessible-in-the-editor)

---
# Class namespaces

For class naming look on [class naming][class-naming].

Whole code should be properly organized to prevent long class names and code bugs. First organizaiton layer are folders. The main folder for all classes and scripts is **`Code`**. Child folders should be named by `type` of code that they will store, but the type should signify a `group` or a `mechanic` that is used by couple of entities or it can be broken into smaller entities/mechanics. For example:

    Code.Ai.Villager
    Code.Ai.Player
    Code.Ai.Enemies

Because every folder creates a `namespace` it is crucial to choose proper names to it. It will prevent long and wrong class names like *Ai_Villager_LearningBrainLayer* and *Ai_Player_LearningBrainLayer*. Instead of this `BrainLayer` will be in `Ai.Villager` and `Ai.Player` namespaces and there will be no need to put whose layer it is, in the class name.

---

# Class organization

Source files should contain only one public type, although multiple internal classes are allowed.

Source files should be given the name of the public class in the file.

Organize namespaces with a clearly defined structure,

Class members should be alphabetized, and grouped into sections:
* Constant Fields
* Static Fields
* Fields
* Constructors
* Properties
* Events / Delegates
* LifeCycle Methods (Awake, OnEnable, OnDisable, OnDestroy)
* Public Methods
* Private Methods
* Nested types

Within each of these groups order by access:
* public
* internal
* protected
* private

```csharp
namespace ProjectName
{
	/// <summary>  
	/// Brief summary of what the class does
	/// </summary>
    public class Account
    {
      #region Fields
      
      [Tooltip("Public variables set in the Inspector, should have a Tooltip")]
      public static string BankName;
      
	  /// <summary>  
	  /// They should also have a summary
	  /// </summary>
      public static decimal Reserves;
 
	  public string BankName;
	  public const string ShippingType = "DropShip";
	  
	  private float _timeToDie;
	  
	  #endregion
	  
	  #region Properties
	  
      public string Number {get; set;}
      public DateTime DateOpened {get; set;}
      public DateTime DateClosed {get; set;}
      public decimal Balance {get; set;}
            
	  #endregion
	 
	  #region LifeCycle
	  
      public Awake()
      {
        // ...
      }
      
      #endregion
	  #region Public Methods
	  
      public AddObjectToBank()
      {
        // ...
      }
      
      #endregion
    }
}
```

---

# Script Templates
To save some time you can overwrite Unity's default script template with your own  to automatically setup the namespace and regions etc. See this Unity [support](https://support.unity3d.com/hc/en-us/articles/210223733-How-to-customize-Unity-script-templates) article to learn how.

---

# Namespace
Use a namespace to ensure your scoping of classes/enum/interface/etc won't conflict with existing ones from other namespaces or the global namespace. The project should at minimum use the projects name for the Namespace to prevent conflicts with any imported Third Party assets.

---

# All Public Functions Should Have A Summary
Simply, any function that has an access modifier of Public should have its summary filled out. 

```csharp
/// <summary>
/// Fire a gun
/// </summary>
public void Fire()
{
// Fire the gun.
}
```

---

# Foldout Groups
If a class has only a small number of variables, Foldout Groups are not required.

If a class has a moderate amount of variables (5-10), all [Serializable](#serializable) variables should have a non-default Foldout Group assigned. A common category is `Config`.

To create Foldout Groups there are 2 options in Unity. 

* The first is to define a `[Serializable] public Class` inside the main class however this can have a performance impact. This allows the use of the same variable name to be shared.
* The second option is to use the Foldout Group Attribute available with [Odin Inspector](https://odininspector.com/).

```csharp
[[Serializable](https://docs.unity3d.com/ScriptReference/Serializable.html)]
public struct PlayerStats
	{
        public int MovementSpeed;
    }
    
[FoldoutGroup("Interactable")]
public int MovementSpeed = 1;
```

---

# Regions
The `#region` directive enables you to collapse and hide sections of code in C# files. The ability to hide code selectively makes your files more manageable and easier to read. 
```csharp
#region "This is the code to be collapsed"
    Private components As System.ComponentModel.Container
#endregion
```

---

# Variables accessible in the Editor
<!-- omit in toc -->
#### Tooltips 
All **Serializable** variables should have a description in their `[Tooltip]` fields that explains how changing this value affects the behavior of the script.

<!-- omit in toc -->
#### Variable Slider And Value Ranges
All **Serializable** variables should make use of slider and value ranges if there is ever a value that a variable should _not_ be set to.

Example: A script that generates fence posts might have an editable variable named `PostsCount` and a value of -1 would not make any sense. Use the range fields `[Range(min, max)]` to mark 0 as a minimum.

If an editable variable is used in a Construction Script, it should have a reasonable Slider Range defined so that someone can not accidentally assign it a large value that could crash the editor.

A Value Range only needs to be defined if the bounds of a value are known. While a Slider Range prevents accidental large number inputs, an undefined Value Range allows a user to specify a value outside the Slider Range that may be considered 'dangerous' but still valid.

--- 
Documentation is based on: https://github.com/justinwasilenko/Unity-Style-Guide


<!-- Links -->
[class-naming]: Pages/Main/Naming-Standards#c-classes