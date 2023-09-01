### For Loop
<details>
<summery>For Loop</summery>

```csharp

for (statement 1; statement 2; statement 3) 
{

  // code block to be executed

}


//Counts Backwards
string name = Console.ReadLine();

for(int i = name.length -1; i <= 0 ; i--);
{
  Console.WriteLine(name[i]);
}


```
</details>

### ForEach Loop

<details>
<summery>ForEach Loop</summery>

```csharp

foreach (type variableName in arrayName) 
{
  // code block to be executed
}

```

</details>

### While Loop
<details>
<summery>While Loop</summery>

```csharp

while (condition) 
{
  // code block to be executed
}


```


</details>

### Access Modifers

<details>

```csharp

//The code is accessible for all classes.
public class Car()
{

}

//The code is only accessible within its own assembly, but not from another assembly.
internal class Car()
{

}

//The code is only accessible within the same class.
private class Car()
{

}

//The code is accessible within the same class, or in a class that is inherited from that class.
protected class Car()
{

}



```
</details>


### Class Design
<details>
<summery>Class<summery>

```csharp
class person()
{
//Full med indhold i forhold til forbug
}
```
</details>


### Instantiation af Object
<details>
<summery>Object<summery>

```csharp
class car()
{

string color = "red"
static void Main(string[] args)
{
 //instantiering af object
 Car Wheels = new Car();
 Console.WriteLine(Wheels.color);

}
```
</details>

### Call Class in HTML

<details>
<summery>Index<summery>

```HTML
@page "/"

<PageTitle>Index</PageTitle>

<h1>Hello, world!</h1>
<h1>@mitNavn.Navn</h1>
Welcome to your new app.

@code{
    MitNavn mitNavn = new MitNavn();
}

<SurveyPrompt Title="How is Blazor working for you?" />

```

```csharp

namespace Inject
{
    public class MitNavn
    {
        public string Navn = "Simon";
    }
}
```
</details>

### Inject a Field

<details>

```HTML
@page "/counter"
@inject MitNavn myService

<PageTitle>Inject</PageTitle>

<h1>Inject</h1>

<h2>@myService.Name</h2>

```

```csharp
namespace Inject
{
    public class MitNavn
    {
        public string Navn = "Simon";
        public string Name { get; set; } = "Simon2";
    }
}
```

</details>



[Tilbage](https://github.com/SimonKJ123/H2_wiki/wiki)
