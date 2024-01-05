11. Eleven kan skelne mellem override og overload af metoder.

**Override**:

* Når du arver fra en baseklasse, kan du erstatte eller "override" en metode i den afledte klasse med en ny implementering.
* Dette sker normalt, når den afledte klasse ønsker at give en specifik implementering af en metode, som allerede er defineret i dens baseklasse.
* For at markere, at du erstatter en metode i en baseklasse, bruger du nøgleordet "override" i sprog som C# eller Java.

Eksempel i C#:
```csharp
class BaseClass
{
    public virtual void Display()
    {
        Console.WriteLine("Base Class Display");
    }
}

class DerivedClass : BaseClass
{
    public override void Display()
    {
        Console.WriteLine("Derived Class Display");
    }
}
```
**Overload**:

* Overload refererer til at have flere metoder i samme klasse med samme navn, men med forskellige parametre (forskellig antal eller typer af parametre).
* Det gør det muligt for en klasse at udføre lignende operationer, men med varierende input.
* Overloading er baseret på signaturerne af metoder, så de skal have enten forskellige antal parametre eller forskellige typer parametre.

Eksempel i C#:
```csharp
class MathOperations
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}
```
Sammenfattende:

* Override handler om at erstatte en metode i en afledt klasse, som allerede er defineret i dens baseklasse.
* Overload handler om at have flere metoder med samme navn i en klasse, men med forskellige parametre.

12. Eleven kan begrunde valget af "access modifiers"/virkefelter.
Access modifiers styrer, hvilken del af din kode der kan tilgås fra andre dele af koden. De spiller en vigtig rolle i at definere, hvordan klasser, metoder, felter og egenskaber er tilgængelige og bruges. Her er nogle access modifiers og deres begrundelser:

1. **Public (offentlig)**:
* **Begrundelse**: Gør elementet tilgængeligt fra enhver del af koden, inklusive uden for klassen eller forsamlingen.
* **Anvendelse**: Bruges, når du ønsker, at et element skal være frit tilgængeligt fra enhver del af programmet.
```csharp
public class Example
{
    public int PublicField;
    public void PublicMethod() { }
}
```

2. **Private (privat)**:
* **Begrundelse**: Begrænser adgangen til elementet kun inden for den samme klasse.
* **Anvendelse**: Bruges, når du ønsker at skjule implementeringsdetaljer og forhindre direkte adgang fra eksterne dele af koden.
```csharp
public class Example
{
    private int privateField;
    private void PrivateMethod() { }
}
```

3. **Protected (beskyttet)**:

* **Begrundelse**: Gør elementet tilgængeligt inden for den samme klasse og dens afledte klasser.
* **Anvendelse**: Bruges, når du ønsker, at elementet skal være tilgængeligt for afledte klasser, men stadig vil begrænse adgangen fra andre dele af koden.
```csharp
public class BaseClass
{
    protected int ProtectedField;
}

public class DerivedClass : BaseClass
{
    public void AccessProtectedField()
    {
        ProtectedField = 10; // Tilladt, da det er beskyttet og afledt klasse kan tilgå det.
    }
}
```

4. **Internal (intern)**:
* **Begrundelse**: Gør elementet tilgængeligt kun inden for den samme forsamling (assembly).
* **Anvendelse**: Bruges, når du ønsker at dele elementer mellem klasser inden for samme assembly, men vil begrænse adgangen fra eksterne assembly'er.
```csharp
internal class InternalExample
{
    internal int InternalField;
}
```

5. **Protected Internal (beskyttet intern)**:
* **Begrundelse**: Gør elementet tilgængeligt inden for samme klasse, dens afledte klasser og inden for samme assembly.
* **Anvendelse**: Bruges, når du vil kombinere egenskaberne af protected og internal.
```csharp
protected internal class ProtectedInternalExample
{
    protected internal int ProtectedInternalField;
}
```
6. **Private Protected (privat beskyttet)**:
* **Begrundelse**: Gør elementet tilgængeligt kun inden for den samme klasse eller dens afledte klasser i samme assembly.
* **Anvendelse**: Bruges, når du vil have adgang i en afledt klasse, men kun inden for samme assembly.

```csharp
public class BaseClass
{
    private protected int PrivateProtectedField;
}

public class DerivedClass : BaseClass
{
    public void AccessPrivateProtectedField()
    {
        PrivateProtectedField = 5; // Tilladt, da det er privat beskyttet og afledt klasse i samme assembly.
    }
}
```

**Begrundelse**:

* Valget af access modifiers afhænger af principperne om informationsskjoldning (encapsulation), sikkerhed og modulær design.
* Ved at begrænse adgangen til felter og metoder kan du opretholde et klart interface og beskytte klassens interne implementering.
* Passende brug af access modifiers hjælper med at reducere kompleksiteten, forbedre sikkerheden og gøre koden mere vedligeholdelig.

13. Eleven kan oprette og implementere et selvudviklet interface.
14. Eleven kan benytte funktion pointer/callback.
15. Eleven kan udarbejde UML klassediagrammer.
16. Eleven kan designe en simpel domænemodel baseret på best practice.
17. Eleven kan redegøre for betydningen af løs kobling og afhængigheder mellem moduler.
18. Eleven kan udføre asynkron programmering med threads, herunder anvende forskellige thread klasser.
19. Eleven kan redegøre for grundlæggende problemstilling med Thread Safety og Atomic State.
20. Eleven kan benytte frameworkets klasser til asynkron programmering, der håndterer problemerne med Thread Safety og synkronisering.
21. Eleven kan oprette en multitrådet applikation samt redegøre for potentielle udfordringer i forhold til tråde, herunder dead locks, live locks og data race.
22. Eleven kan redegøre for mulighederne ved at anvende anonyme metoder og Lambda metoder.
