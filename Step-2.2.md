[Non è possibile realizzare la codifica con int](https://stackoverflow.com/a/17713185/19370254)

Funzione che serve per capire se il carattere è presente o meno nella stringa
```
void presenza(char* arr, int lett[])
{
	int i, j=0;
	
	for(i=0; i<=N; i++)
	{
		if(i!=10 && i!=13)
		{
			do
			{
				if((char)i==arr[j])
				{
					lett[i]=1;
				}
				j++;
			}while(arr[j]!='\0');
			j=0;
		}
	}
}
```
Funzione per la codifica di un singolo carattere
```
void codificacaratteri(Nodo* f, char lettera, Codifica* codi)
{
	int j;
	
	if(f!=NULL)
	{
		if(f->lett!=lettera)
		{
			if(f->sx->lett==lettera)
			{
				codi->val=0;
			}
			else
			{
				codi->val=1;
				codi->succ=(Codifica*)malloc(sizeof(Codifica));
				codificacaratteri(f->dx, lettera, codi->succ);
			}
		}
	}
}
```

Ciclo iterativo per codificare tutti i nodi e per stampare le codifiche
```
for(i=0; i<N; i++)
{
	codi=(Codifica*)malloc(sizeof(Codifica));
	if(lettere[i]==1)
	{
		codificacaratteri(p[0], (char)i, codi);
		fprintf(fp, "%c ", char(i));
		pointer=codi;
		do
		{
			fprintf(fp,"%d", pointer->val);
			pointer=pointer->succ;
		}while(pointer!=NULL);
		fprintf(fp, "\n");
	}
	free(codi);
}
```