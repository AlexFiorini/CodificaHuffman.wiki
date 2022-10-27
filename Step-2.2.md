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
	if(lettere[i]==1)
	{
		codificacaratteri(p[0], (char)i, 0, codifica);
		printf("%c -> ", char(i));
		for(j=0; j<N; j++)
		{
			if(codifica[j]<=1)
			{
				printf("%d", codifica[j]);
			}
			codifica[j]=2;
		}
		printf("\n");
	}
}
```