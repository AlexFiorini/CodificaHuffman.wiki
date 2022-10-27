Lo step 2 è diviso a sua volta in 4 punti.
1. Creare l’albero binario delle codifiche ed aggiornarlo ad ogni iterazione.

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
Funzione Crea (creazione albero)
```
Nodo* Crea(char lett, int freq)
{
	Nodo *p;
	p=(Nodo*)malloc(sizeof(Nodo));
	p->freq=freq;
	p->lett=lett;
	p->sx=NULL;
	p->dx=NULL;
	return p;
}
```
Funzione che legge la stringa inserita in ingresso
```
char* readinput()		
{
#define CHUNK 200
   char* input = NULL;
   char tempbuf[CHUNK];
   size_t inputlen = 0, templen = 0;
   do {
       fgets(tempbuf, CHUNK, stdin);
       templen = strlen(tempbuf);
       input = (char*)realloc(input, inputlen+templen+1);
       strcpy(input+inputlen, tempbuf);
       inputlen += templen;
    } while (templen==CHUNK-1 && tempbuf[CHUNK-2]!='\n');
    return input;
}
```
Funzione che calcola la frequenza delle lettere
```
void contacaratteri(char* arr, int freq[])		
{
	int i=0, j=0;
	
	for(i=0;i<=255;i++)
	{
		if(i!=10 && i!=13)
		{
			do
			{
				if((char)i==arr[j])
				{
					freq[i]++;
				}
				j++;
			}while(arr[j]!='\0');
			j=0;
		}
	}
}
```
Funzione che riordina l'array p
```
void selectionSort()					
{
    int i, j, min_idx;
    
    
    for(i=0; i<N; i++) 
	{
		if(p[i]!=NULL)
		{
			// min_idx = posizione del minore
	        min_idx=i;
		
			for(j=i+1; j<N; j++)
	        {
	        	if(p[j]!=NULL)
	        	{
	        		if(p[j]->freq < p[min_idx]->freq)
		            {
		            	min_idx=j;
					}
				}
			}
	        if(min_idx!=i)
	        {
	        	Nodo* temp = p[min_idx];
				p[min_idx] =  p[i];
				p[i] = temp;
			}	
		}
    }
}
```
Funzione che sposta i NULL alla fine dell'array p
```
void spostanull()						
{
	int i, j;
	for(j=0;j<255;j++)
	{
		for(i=0;i<255;i++)
		{
			if(p[i]==NULL)
			{
				p[i]=p[i+1];
				p[i+1]=NULL;
			}
		}
	}
}
```
Funzione che sposta i nodi intermedi
```
void spostanodiint()
{
	int k, l, i;
	Nodo *temp=NULL;
	
	for(l=0;l<255;l++)
	{
		for(k=1;k<255;k++)
		{
			if((p[l]!=NULL && p[k]!=NULL) && (p[l]->lett == (char)3) && (p[k]->freq == p[k]->freq))
			{
				temp=p[l];
				p[l]=p[k];
				p[k]=temp;
				Sleep(1);
			}
		}
	}
}
```
Funzione che somma i nodi e li mette in un nodo intermedio
```
void sommanodi(Nodo* f, Nodo* q)		
{
	int i;
	Nodo* inte=(Nodo*)malloc(sizeof(Nodo));
	inte->dx=(Nodo*)malloc(sizeof(Nodo));
	inte->sx=(Nodo*)malloc(sizeof(Nodo));
	inte->freq=f->freq+q->freq;
	
	if(f->freq>=q->freq)
	{
		inte->dx=f;
		inte->sx=q;
	}
	else
	{
		inte->dx=q;
		inte->sx=f;
	}
	inte->lett=(char)3;
	
	p[1]=inte; //p[1] mettici il nuovo puntatore
	p[0]=NULL; //p[0] mettici NULL
	
	spostanull();
	selectionSort();
	spostanodiint();
	
	for(i=0; i<N; i++)
	{
		if(p[i]!=NULL)
		printf("i=%d val=%d lett=%c\n", i, p[i]->freq, p[i]->lett);
	}
	printf("\n\n");
}
```