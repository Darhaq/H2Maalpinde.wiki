**11. Eleven kan skelne mellem override og overload af metoder**.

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

**12. Eleven kan begrunde valget af "access modifiers"/virkefelter**.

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

**13. Eleven kan oprette og implementere et selvudviklet interface**.

At oprette og implementere et selvudviklet interface i objektorienteret programmering er en vigtig del af at definere kontrakter mellem forskellige klasser. Her er en generel proces for at oprette og implementere et interface, og jeg vil give et eksempel i C#:

**Oprettelse af Interface**:

```csharp
// Eksempel på et interface
public interface IShape
{
    // Signaturer af metoder, egenskaber eller andre medlemmer
    double CalculateArea();
    void Display();
}
```

**Implementering af Interface i en Klasse**:

```csharp
// Klasse, der implementerer interfacet
public class Circle : IShape
{
    // Implementering af metoden fra interfacet
    public double CalculateArea()
    {
        // Logik for at beregne området af en cirkel
        return Math.PI * Math.Pow(radius, 2);
    }

    // Implementering af en anden metode fra interfacet
    public void Display()
    {
        Console.WriteLine("This is a circle.");
    }

    // Yderligere egenskaber og medlemmer specificerede af klassen
    private double radius;
    
    // Konstruktør
    public Circle(double radius)
    {
        this.radius = radius;
    }
}
```

**Brug af Interfacet**:

```csharp
class Program
{
    static void Main()
    {
        // Opretter et objekt af klassen Circle
        Circle myCircle = new Circle(5);

        // Bruger metoder fra interfacet
        double area = myCircle.CalculateArea();
        myCircle.Display();

        // Yderligere brug af klassens egne medlemmer
        Console.WriteLine($"Radius of the circle: {myCircle.Radius}");
    }
}
```
**Begrundelse**:

* Et interface definerer en kontrakt, som klasser kan implementere. Det specificerer, hvilke metoder eller egenskaber en klasse skal indeholde.
* Når en klasse implementerer et interface, forpligter den sig til at give en implementering af alle metoder og egenskaber, der er defineret i interfacet.
* Dette letter genbrug af kode, da forskellige klasser kan implementere det samme interface og alligevel have forskellige interne implementeringer.
* Interfaces understøtter også polymorfisme, hvilket betyder, at objekter af klasser, der implementerer det samme interface, kan behandles ens i visse sammenhænge.

14. Eleven kan benytte funktion pointer/callback.

I C# bruges funktion pointers ikke på samme måde som i sprog som C eller C++, men i stedet bruger man delegates og events for at opnå lignende funktionalitet. Her er et eksempel på, hvordan du kan bruge delegates som funktionspointers i C#:

```csharp
using System;

// Definition af en delegate med en signatur, der matcher en funktion, der tager to heltal og returnerer en int
public delegate int Operation(int a, int b);

class Program
{
    static void Main()
    {
        // Opret en instans af delegerede og tildel 'Add' metoden
        Operation addDelegate = Add;

        // Brug af delegerede til at kalde 'Add' metoden
        int result1 = Calculate(5, 3, addDelegate);

        // Opret en ny instans af delegerede og tildel 'Multiply' metoden
        Operation multiplyDelegate = Multiply;

        // Brug af delegerede til at kalde 'Multiply' metoden
        int result2 = Calculate(5, 3, multiplyDelegate);

        Console.WriteLine($"Resultatet af addition: {result1}");
        Console.WriteLine($"Resultatet af multiplikation: {result2}");
    }

    // Metode, der tager to heltal og en delegerede som argument
    static int Calculate(int a, int b, Operation operation)
    {
        // Brug af delegerede til at udføre en bestemt operation
        return operation(a, b);
    }

    // To eksempler på metoder, der matcher signaturen for delegerede
    static int Add(int a, int b)
    {
        return a + b;
    }

    static int Multiply(int a, int b)
    {
        return a * b;
    }
}
```
I dette eksempel:

* **'Operation'** er en delegate, der definerer signaturen for funktioner, der tager to heltal som input og returnerer en int.
* **'Calculate'**-metoden tager to heltal og en **'Operation'**-delegerede som argument og bruger denne delegerede til at udføre en bestemt operation.
* **'Add'** og **'Multiply'** er to metoder, der matcher signaturen for **'Operation'**-delegerede og udfører addition og multiplikation, henholdsvis.
* I **'Main'**-metoden opretter vi instanser af delegerede og bruger dem til at kalde begge operationer og udskrive resultaterne.

Dette eksempel illustrerer brugen af delegates som funktionspointers i C#. 

15. Eleven kan udarbejde UML klassediagrammer.



16. Eleven kan designe en simpel domænemodel baseret på best practice.
17. Eleven kan redegøre for betydningen af løs kobling og afhængigheder mellem moduler.
18. Eleven kan udføre asynkron programmering med threads, herunder anvende forskellige thread klasser.
19. Eleven kan redegøre for grundlæggende problemstilling med Thread Safety og Atomic State.
20. Eleven kan benytte frameworkets klasser til asynkron programmering, der håndterer problemerne med Thread Safety og synkronisering.
21. Eleven kan oprette en multitrådet applikation samt redegøre for potentielle udfordringer i forhold til tråde, herunder dead locks, live locks og data race.
22. Eleven kan redegøre for mulighederne ved at anvende anonyme metoder og Lambda metoder.
