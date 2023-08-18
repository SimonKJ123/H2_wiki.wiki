using System;

namespace Arial_Omkreds
{
    public class ClassA
    {
        private ClassB _bInstance;

        public ClassA()
        {
            _bInstance = new ClassB();
        }

        public void Run()
        {
            do
            {
                Console.WriteLine(
                    $"Calculate Area and Circumference" + Environment.NewLine +
                    $"Press 1 For Triangle\n" +
                    $"Press 2 For Rectangle\n" +
                    $"Press 3 For Circle\n" +
                    $"Press 4 For Parallelogram\n" +
                    $"Press 5 For Trapezoid\n" +
                    $"Press (0) to Exit\n\n");

                ConsoleKeyInfo info = Console.ReadKey();
                Console.WriteLine();

                switch (info.KeyChar)
                {
                    case '1':
                        CalculateTriangle();
                        break;

                    case '2':
                        CalculateRectangle();
                        break;

                    case '3':
                        CalculateCircle();
                        break;

                    case '4':
                        CalculateParallelogram();
                        break;

                    case '5':
                        CalculateTrapezoid();
                        break;

                    case '0':
                        Environment.Exit(0);
                        break;

                    default:
                        Console.WriteLine("Invalid selection. Please try again.");
                        Console.ReadKey();
                        Console.Clear();
                        break;
                }

            } while (true);
        }


        public void CalculateTriangle()
        {
            Console.Write("Enter base length: ");
            double baseLength = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double triangleArea = _bInstance.TriangleArea(baseLength, height);
            Console.WriteLine($"Triangle Area: {triangleArea}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateRectangle()
        {
            Console.Write("Enter length: ");
            double length = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter width: ");
            double width = Convert.ToDouble(Console.ReadLine());

            double rectangleArea = _bInstance.RectangleArea(length, width);
            double rectangleCircumference = _bInstance.RectangleCircumference(length, width);

            Console.WriteLine($"Rectangle Area: {rectangleArea}");
            Console.WriteLine($"Rectangle Circumference: {rectangleCircumference}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateCircle()
        {
            Console.Write("Enter radius: ");
            double radius = Convert.ToDouble(Console.ReadLine());

            double circleArea = _bInstance.CircleArea(radius);
            double circleCircumference = _bInstance.CircleCircumference(radius);

            Console.WriteLine($"Circle Area: {circleArea}");
            Console.WriteLine($"Circle Circumference: {circleCircumference}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateParallelogram()
        {
            Console.Write("Enter base length: ");
            double baseLength = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double parallelogramArea = _bInstance.ParallelogramArea(baseLength, height);
            Console.WriteLine($"Parallelogram Area: {parallelogramArea}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateTrapezoid()
        {
            Console.Write("Enter upper base length: ");
            double upperBase = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter lower base length: ");
            double lowerBase = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double trapezoidArea = _bInstance.TrapezoidArea(upperBase, lowerBase, height);
            Console.WriteLine($"Trapezoid Area: {trapezoidArea}");
            Console.ReadKey();
            Console.Clear();
        }
    }
}using System;

namespace Arial_Omkreds
{
    public class ClassA
    {
        private ClassB _bInstance;

        public ClassA()
        {
            _bInstance = new ClassB();
        }

        public void Run()
        {
            do
            {
                Console.WriteLine(
                    $"Calculate Area and Circumference" + Environment.NewLine +
                    $"Press 1 For Triangle\n" +
                    $"Press 2 For Rectangle\n" +
                    $"Press 3 For Circle\n" +
                    $"Press 4 For Parallelogram\n" +
                    $"Press 5 For Trapezoid\n" +
                    $"Press (0) to Exit\n\n");

                ConsoleKeyInfo info = Console.ReadKey();
                Console.WriteLine();

                switch (info.KeyChar)
                {
                    case '1':
                        CalculateTriangle();
                        break;

                    case '2':
                        CalculateRectangle();
                        break;

                    case '3':
                        CalculateCircle();
                        break;

                    case '4':
                        CalculateParallelogram();
                        break;

                    case '5':
                        CalculateTrapezoid();
                        break;

                    case '0':
                        Environment.Exit(0);
                        break;

                    default:
                        Console.WriteLine("Invalid selection. Please try again.");
                        Console.ReadKey();
                        Console.Clear();
                        break;
                }

            } while (true);
        }


        public void CalculateTriangle()
        {
            Console.Write("Enter base length: ");
            double baseLength = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double triangleArea = _bInstance.TriangleArea(baseLength, height);
            Console.WriteLine($"Triangle Area: {triangleArea}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateRectangle()
        {
            Console.Write("Enter length: ");
            double length = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter width: ");
            double width = Convert.ToDouble(Console.ReadLine());

            double rectangleArea = _bInstance.RectangleArea(length, width);
            double rectangleCircumference = _bInstance.RectangleCircumference(length, width);

            Console.WriteLine($"Rectangle Area: {rectangleArea}");
            Console.WriteLine($"Rectangle Circumference: {rectangleCircumference}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateCircle()
        {
            Console.Write("Enter radius: ");
            double radius = Convert.ToDouble(Console.ReadLine());

            double circleArea = _bInstance.CircleArea(radius);
            double circleCircumference = _bInstance.CircleCircumference(radius);

            Console.WriteLine($"Circle Area: {circleArea}");
            Console.WriteLine($"Circle Circumference: {circleCircumference}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateParallelogram()
        {
            Console.Write("Enter base length: ");
            double baseLength = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double parallelogramArea = _bInstance.ParallelogramArea(baseLength, height);
            Console.WriteLine($"Parallelogram Area: {parallelogramArea}");
            Console.ReadKey();
            Console.Clear();
        }

        public void CalculateTrapezoid()
        {
            Console.Write("Enter upper base length: ");
            double upperBase = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter lower base length: ");
            double lowerBase = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter height: ");
            double height = Convert.ToDouble(Console.ReadLine());

            double trapezoidArea = _bInstance.TrapezoidArea(upperBase, lowerBase, height);
            Console.WriteLine($"Trapezoid Area: {trapezoidArea}");
            Console.ReadKey();
            Console.Clear();
        }
    }
}