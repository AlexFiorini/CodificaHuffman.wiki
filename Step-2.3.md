Richiama la funzione nel main e stampa al video la concatenazione dei bit della stringa
```
parola=codificapar(stringa);
printf("Parola codificata: \n%s", parola);
```

Funzione che tramite la strcpy e la strcat concatena i bit delle varie codifiche dei caratteri e ritorna la parola
```
char* codificapar(char *stringa)
{
	char parola[N]="", codifica[N];
	int i=0, j=strlen(stringa);
	do
	{
		char *codi=recuperacod(stringa[i]);
		strcpy(codifica, codi);
		strcat(parola, codi);
		i++;
	}while(i<j-1);
	return parola;
}
```
Funzione che recupera le codifiche presenti nel file
```
char* recuperacod(char lettera)
{
    char lett, c, nul[N], car[N], *six=NULL, *dix=NULL;
    FILE *fp=fopen("Codifiche.txt", "r");
	while(!feof(fp))
	{
		fscanf(fp, "%c", &lett);            
		if(lett==lettera)
		{
			fscanf(fp, "%c", &c);         
			fgets(car, N, fp);            
			fclose(fp);
			for(int i = 0; i < N; i++)
			{
				if(car[i]==char(10) || car[i]==char(13))
				{
					car[i] = (char) 0;
				}
			}
			return car;
		}
		else
		{
			fscanf(fp, "%c", &c);         
			fgets(car, N, fp);            		
                }
	}
}
```