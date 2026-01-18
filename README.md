# DZ_6_3 (Числа Фибоначчи)

#include <iostream>
#include <string>
#include <math.h>

using namespace std;

unsigned long long fib(int n)
{
  if (n == 0) return 0;
  if (n == 1) return 1;

  return fib(n - 1) + fib(n - 2);
}


int main()
{
  setlocale(LC_ALL, "Russian");

  int n;
  cout << "Введите число:";
  cin >> n;

  cout << "Числа Фибоначчи:";
  for (int i = 0; i < n; i++)
  {
    cout << fib(i) << " ";
  }

  return 0;
}
