
```csharp

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Arial_Omkreds
{


        public class ClassB
        {
            public double TriangleArea(double baseLength, double height)
            {
                return 0.5 * baseLength * height;
            }

            public double RectangleArea(double length, double width)
            {
                return length * width;
            }

            public double RectangleCircumference(double length, double width)
            {
                return 2 * (length + width);
            }

            public double CircleArea(double radius)
            {
                return Math.PI * radius * radius;
            }

            public double CircleCircumference(double radius)
            {
                return 2 * Math.PI * radius;
            }

            public double ParallelogramArea(double baseLength, double height)
            {
                return baseLength * height;
            }

            public double TrapezoidArea(double upperBase, double lowerBase, double height)
            {
                return 0.5 * (upperBase + lowerBase) * height;
            }
        }

    }




```