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

**Private (privat)**:
* **Begrundelse**: Begrænser adgangen til elementet kun inden for den samme klasse.
* **Anvendelse**: Bruges, når du ønsker at skjule implementeringsdetaljer og forhindre direkte adgang fra eksterne dele af koden.
```csharp
public class Example
{
    private int privateField;
    private void PrivateMethod() { }
}
```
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
