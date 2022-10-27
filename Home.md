Librerie utilizzate
```
#include <stdio.h>
#include <iostream>
#include <algorithm>
#include <string.h>
#include <windows.h>
#include <malloc.h>
#include <bits/stdc++.h>
```
Struct Nodo
```
typedef struct Nodo{
    int freq;	
    char lett; 
    int codifica[255];
    struct Nodo *sx;
    struct Nodo *dx;
}Nodo;
```
Struct Codifica
```
typedef struct Codifica{
	int val;
	struct Codifica *succ;
}Codifica;
```
Prototipi delle funzioni utilizzate
```
Nodo* Crea(char lett, int freq);
char* readinput();
void contacaratteri(char* arr, int freq[]);
void selectionSort();
void spostanull();
void sommanodi(Nodo* f, Nodo* q);
```
Array di puntatori di tipo Nodo
```
Nodo **p = new Nodo *[N];
```
