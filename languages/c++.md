## main.cpp strucuture

```c++
#include <iostream>

using namespace std;

int main() {

  return 0;
}
```

## Compilar

`g++ main.cpp -o main && ./main`

## Variables

> SIEMPRE inicializa las variables

- constantes: `constexpr int edad = 9`
- variables: `char letra = 'A'`

## Console

```c++
// imprimir en consola
cout << "Dime tu edad: "

// pedir input al usuario
int edad
cin >> edad
```

## Arrays

```c++
// int num [cantidad de elementos] = {ele1, ele2, ele3, ...eleN};
int num[6] = {1, 2, 3, 4, 5, 6};

for (int n: num) {
    cout << n;
}

// sizeof => obtiene la cantidad de bytes de un elemento

// obtener el length del array
int size = sizeof(num) / sizeof(num[0]);
// divide la cantidad de bytes totales del array entre la cantidad de bytes de un elemento para obtener la cantidad de elementos
// solo funciona con elementos del mismo tipo de dato
```

## Arrays bidimencionales (matrices)
```c++
    int matriz[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };

    cout << matriz[1][1];

```