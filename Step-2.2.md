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
Funzione che salva la codifica di ogni carattere all'interno dell'array codifica che si trova nella struct
```
void salvacod(Nodo* f)
{
	char lett, c, nul[N];
	FILE *fp=fopen("Codifiche.txt", "r");
	int i, flag=0;
	fseek(fp, 0, SEEK_END);
	unsigned long position, end=ftell(fp);
	fseek(fp, 0, SEEK_SET);
	
	if(f!=NULL)
	{
		if(f->lett==(char)3)
		{
			fclose(fp);
			salvacod(f->sx);
			salvacod(f->dx);	
		}
		else
		{
			do
			{
				i=-1;
				fscanf(fp, "%c", &lett);						//Leggi lettera
				if(lett!=f->lett)
				{
						fscanf(fp, "%c", &c);		//Leggi spazio
						fgets(nul, N, fp);			//Leggi stringa
				}
				else
				{
					c=fgetc(fp);					//Spazio
					position=ftell(fp);				//Salva posizione prima cifra
					do
					{
						c=fgetc(fp);
						i++;
					}while(c=='1' || c=='0');		//Calcola dimensioni codifica
					fseek(fp, position, SEEK_SET);	//Torna alla prima cifra
					
					char codifica[i];				//Crea array
					fgets(codifica, N, fp);			//Leggi codifica
					strcpy(f->codifica, codifica);
					fclose(fp);
					salvacod(f->sx);
					salvacod(f->dx);
					flag=1;
				}
			}while(ftell(fp)!=end && flag!=1);
		}
	}
	fclose(fp);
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