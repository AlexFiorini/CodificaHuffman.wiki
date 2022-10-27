Welcome to the CodificaHuffman!
<br/>
<br/>
<br/>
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
Creazione della struct Nodo
```
typedef struct Nodo{
    int freq;	
    char lett; 
    int codifica[255];
    struct Nodo *sx;
    struct Nodo *dx;
}Nodo;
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
