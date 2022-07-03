# Practice 5, 摄氏温度转换华氏温度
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