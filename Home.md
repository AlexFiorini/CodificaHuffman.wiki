Librerie utilizzate
```
#include <stdio.h>
#include <iostream>
#include <algorithm>
#include <string.h>
#include <windows.h>
#include <malloc.h>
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
Prototipi delle funzioni utilizzate
```
Nodo* Crea(char lett, int freq);
char* readinput();
void contacaratteri(char* arr, int freq[]);
void presenza(char* arr, int lett[]);
//Step 2.1
void selectionSort();
void spostanull();
void sommanodi(Nodo* f, Nodo* q);
//Step 2.2
void codificacaratteri(Nodo* f, char lettera, char* codi);
void salvacod(Nodo* f);
//Step 2.3
char* codificapar(char *stringa);
char* recuperacod(char lettera);
//Step 2.4
void decodepar(Nodo *f, char *stringa);
//Stampa albero
void Stampaalbero(Nodo * root, int space);
```
Array di puntatori di tipo Nodo
```
Nodo **p = new Nodo *[N];
```
