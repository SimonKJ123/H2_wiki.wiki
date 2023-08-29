## Program.CS
```csharp

using KnotConverter;
using System;

namespace KnotConverter
{
    //[AccessModifer] [ReturnType] [Name] 
    public class Program
   {
        //[AccessModifer] [ReturnType] [Name] [Parameter]
        static void Main(string[] args)
        {
            A aInstanceView = new A();
           
            aInstanceView.Run();
            aInstanceView.DisplayConversionResults();
            aInstanceView.ViewKmToKnots();

        }
   }
}


```
## ClassA

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace KnotConverter
{
    //[AccessModifer] [ReturnType] [Name]
    public class A
    {
        ////[AccessModifer] [Name] [Field]
        private B _bInstance;

        //[AccessModifer]  [Name] [Parameter]
        public A()
        {
            _bInstance = new B();
        }
        //[AccessModifer] [ReturnType] [Name] [Parameter]
        public void Run()
        {
            do
            {
                Console.WriteLine(
                    $"Convert distance" + Environment.NewLine +
                    $"Press 1 For Knots to Km/h\n" +
                    $"Press 2 For Km/h to Knots\n" +
                    $"Press (0) to Exit\n\n");

                ConsoleKeyInfo info = Console.ReadKey();
                Console.WriteLine();

                switch (info.KeyChar)
                {
                    case '1':
                        DisplayConversionResults();
                        break;

                    case '2':
                        ViewKmToKnots();
                        break;

                    case '0':
                        Environment.Exit(0);
                        break;

                    default:
                        Console.WriteLine("Invalid selection. Please try again.");
                        break;
                }
                

            } while (true); ; 
        }
        //[AccessModifer] [ReturnType] [Name]  [Parameter]
        public void DisplayConversionResults()
        {

            Console.Write("Enter knots value: ");
            double knotsValue = Convert.ToDouble(Console.ReadLine());

            double kmh = _bInstance.KnotsToKmh(knotsValue);
            Console.WriteLine($"{knotsValue} knots is equal to {kmh} km/h");
            Console.ReadKey();
            Console.Clear();
        }
        //[AccessModifer] [ReturnType] [Name] [Parameter]
        public void ViewKmToKnots()
        {
            Console.Write("Enter km/h value: ");
            double kmhValue = Convert.ToDouble(Console.ReadLine());

            double knotsFromKmh = _bInstance.KmhToKnots(kmhValue);
            Console.WriteLine($"{kmhValue} km/h is equal to {knotsFromKmh:F2} knots");
            Console.ReadKey();
            Console.Clear();
        }

    }

}
```

## ClassB

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace KnotConverter
{
    class B
    {
        public B()
        {
            
        }

        public double KnotsToKmh(double knots)
        {
            double kmh = knots * 1.852;
            return kmh;
        }

        public double KmhToKnots(double kmh)
        {
            double knots = kmh / 1.852;
            return knots;
        }
    }

}



```

[Tilbage](https://github.com/SimonKJ123/H2_wiki/wiki/SKP)