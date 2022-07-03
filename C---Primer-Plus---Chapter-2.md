# Practice 5: 摄氏温度转换华氏温度
```
// Practice 5, 摄氏温度转换华氏温度
#include <iostream>
double func_1(double t);

int main()
{
    using namespace std;
    double Centigrade;
    cout << "Please enter a Celsius value: ";
    cin >> Centigrade;
    cout << Centigrade << " degrees Celsius is " << func_1(Centigrade) << " degrees Fahrenheit." << endl;
    return 0;
}

double func_1(double t)
{
    return 1.8 * t + 32.0;
}
```

---
# Practice 7: 打印时间
```
// Practice 7, 打印时间
#include <iostream>
using namespace std;
void timer(int hour, int min);

int main()
{
    int hour;
    cout << "Enter the number of hours: ";
    cin >> hour;
    int minite;
    cout << "Enter the number of miniters: ";
    cin >> minite;
    timer(hour, minite);
    return 0;
}

void timer(int h, int m)
{
    std::cout << "Time: " << h << ":" << m << std::endl;
}

```