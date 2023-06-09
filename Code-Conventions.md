## Reasoning
> We use the regular C# Coding conventions set by Microsoft. These are quite easy to follow and most resources online follow them, making it easy to implement any outside code if deemed necessary while making it easier for others to understand our code at a glance. You can find a more in-depth dive into these conventions here [C# Common Coding Conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions)
<br>

## Code conventions
•	Namespaces: PascalCase.

```csharp
namespace Dingus 
{

}
```
•	Classes & Methods: PascalCase.
```csharp
public class Dingus
{
    private void ArmingTheNugget()
    {
         print("I'm arming the nug!");
    }
}
```
•	Fields: camelCase.
```csharp
private int gritAmount = 1;
```
•	Static Fields: PascalCase.
```csharp
public static string Name = "Frank"
```
•	Properties: PascalCase.
```csharp
private bool _nugget;
public bool Nugget
{
    get { return _nugget; }
    set { _nugget = value; }
}
```
•	Parameters: camelCase.
```csharp
public void DeskSlam(bool puckcellDropped)
{
    if(!puckcellDropped) return;
    print("OH MY PUCKCELL");
}
```
•	“On” prefix for events and actions.
```csharp
public UnityEvent onGettingCrappyCar; 
```

## Best practices
•	Always use access level modifiers with priority for private.
```csharp
Private > Protected > Public
```
•	Use single declaration per line.
<br>Yes:
```csharp
{
    private float _number1;
    private float _number2;
    private float _number3;
}
```
No:
```csharp
{
    private float _number1, _number2, _number3;
}
```
•	Declare only one class/interface per source file.

•	Preface interfaces with an "I."
```csharp
public class Dog IWalk
```
•	Use proper tab spacing to organize code in respective nests.
<br>Yes:
```csharp
public class Cat
{
    private void Meow()
    {
        print("Meow!");
    }
}
```
No:
```csharp
public class Ferrt()
{
  private void snarl ()
{
  //Seriously how do youexplain what a Ferret sounds like
  print("aldskjsa");
}
}
```
•	Use proper brace style: braces on their own line.
<br>Yes:
```csharp
public class James
{

}
```
No:
```csharp
public class Frank {

}
```
•       Use Single-Line if-statements where possible
<br>
Yes:
```csharp
if(!headphones.IsStinky) return;
BlowUp(headphones);
```
No:
```csharp
if(headphones.IsStinky)
{
    BlowUp(headphones);
}
return; 
```
•       Avoid nesting with returns
See above <br>
•	Be cautious with public fields, prefer properties.






