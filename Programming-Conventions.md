## Contents
* [Code Style](#code-style)
* [Code Design](#code-design)
* [Components and Fields](#components-and-fields)
* [Common Unity Traps](#common-unity-traps)

---

### Code Style

1. File names use [PascalCase](https://techterms.com/definition/pascalcase), i.e. `ShipController.cs `

2. Brackets should always open on a new line, unless they are empty or part of an accessor (see item 3), i.e.
```csharp
public void ShipController 
{
    public void Start()
    {
        // some logic
    }
}
```

3. Classes, structs, enums, enum values, methods and properties use [PascalCase](https://techterms.com/definition/pascalcase), i.e. 
```csharp
// Everything here should have XML comments, as described below in item 8.

public struct State { } // It is okay to use brackets on a single line if they have no content

public enum ShipType { }

public class ShipController
{ 
    public bool IsAlive { get; private set; } // It is okay to use brackets on a single line for accessors
    public void Change(State state)
    {

    }
}
```

4. Constants use Uppercase Snake Case, i.e.
```csharp
public const int FILE_PATH = "Resources/Module.asset"; // For compile time constants

private static readonly int PLAYER_MASK = LayerMask.GetMask("Player"); // For dynamic constants
```

5. Variables and non-public fields (excluding constants) use [camelCase](https://techterms.com/definition/camelcase) with no prefixs, i.e.
```csharp
private float health;
```

6. Declare variables near where they are used, not at the top of the class, i.e.
```csharp
public class ShipController
{
    // start of the class

    // bunch of stuff

    private float duration;
    private IEnumerator FadeEffect() // XML is NOT needed for private methods, so you can bundle stuff (see item 7).
    {
        duration += 1;
        yield return null;
    }
}
```

7. Use full expressions in conditions, i.e.
```csharp
if (something == null) { } // Yes
if (!something)        { } // No

if (value == false)    { } // Yes
if (!value)            { } // No
```

8. All classes, public methods and public properties should have `XML` comments (prefixed with `///`). Document and explain code which other classes can interact with. You can create these very quickly in Visual Studio by typing `///` just above a function, Intellisense will auto-fill the template for you.
```csharp
/// <summary>
/// This is an example description.                       <- (normal sentence)
/// </summary>
/// <param name="value">The new value to set.</param>
/// <returns>True if succeeded, otherwise false.</returns>
```

9. Use tabs for indenting and `CRLF` for line endings. Just ensure you have Adaptive Formatting enabled and you won't need to worry about it (`Options / Text Editor / Advanced / Use Adaptive Formatting`). However be aware that Unity boilerplate code (the default `Start` and `Awake` methods) will always use spaces. In the bottom right of Visual Studio you can click on the `MIXED`/`Spaces` option and change it to `Tabs` and the entire file will be fixed.

---

### Code Design
1. Keep cohesion high; a script should contain exactly what it needs to, it should not have various random functions or classes within it.

2. Don't indent too much; if you have more than 6 or 7 tabs you need to un-nest your code with sensible functions.

3. Prefer hard-types over strings; use an enum, numeric type or custom class (whatever is more appropriate).

4. Most strings should be constants; if you have strings in your scripts use constants to limit the possibility of mistakes.

5. Don't let a script get too long; most scripts should not contain more than 500 lines of code. Consider refactoring if a script gets too large.

---

### Components and Fields

1. Where possible, use Odin attributes instead of normal Unity attributes with the namespace `Sirenix.OdinInspector`. Learn about Odin's attributes in `Tools / Odin Inspector / Attribute Overview`. Odin is far more flexible and with some practice you will be way more productive.

2. Expose private fields with `[SerializeField]`. Do not use public fields, if other classes need access use a property to wrap it, i.e.
```csharp
public class ShipController
{
    [SerializeField, PropertyRange(0, 1)]
    private float speed; // "PropertyRange" is Odin's version of "Range"

    public float Speed { get => speed; }
}
```

---

### Common Unity Traps
1. In Unity a `MonoBehaviour` can be null while code inside the script is running, seriously, i.e. `if (this == null)` will be true if the object is scheduled to be destroyed at the end of the frame. In no other situation in C# is it possible for `this` to be null in its own code.

2. As mentioned in item 8 of [Code Style](#code-style), Unity boiler-plate code for scripts includes spaces instead of tabs, change it when you edit new scripts to tabs with the method described in item 8.

3. GameObjects will not be initialised in time if they are instantiated, ensure you are using `Awake` for initialisation.

---

From here if you need to contribute to the Git project you need to checkout the [[Git Conventions|Git Conventions]]