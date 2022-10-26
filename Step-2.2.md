[Non è possibile realizzare la codifica con int](https://stackoverflow.com/a/17713185/19370254)


Funzione per la codifica di un singolo carattere
```
void codificacaratteri(Nodo* f, char lettera, int i, int codi[])
{
	int j;
	
	if(f!=NULL)
	{
		if(f->lett==lettera)
		{
			for(j=0; j<N; j++)
			{
				f->codifica[j]=codi[j];
			}
		}
		else
		{
			if(f->sx->lett==lettera)
			{
				codi[i]=0;
				for(j=0; j<N; j++)
				{
					f->codifica[j]=codi[j];
				}
			}
			else
			{
				codi[i]=1;
				i++;
				codificacaratteri(f->dx, lettera, i, codi);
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