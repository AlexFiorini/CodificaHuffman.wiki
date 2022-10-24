[Testo esercizio](https://docs.google.com/document/d/1urZs9q0AfV89-GRBAMODZaGYcn4i3K5XobsqYbScZYg)

Il compito dello step 1 era quello che, ricevuta una stringa in ingresso il programma doveva costruire e stampare a video le matrici delle frequenze dei caratteri presenti nella stringa.

Calcolo della lunghezza della stringa ricevuta in ingresso.
```
int Lunghezza (char s[100])  
{
	int i;
	i=0;
	do
	{
	   i++;
	}while(s[i]!='\0');
  	return i;
}
```

Inizializzazione di un array di puntatori di tipo intero.
```
int **mat=new int *[100];
```

Creazione degli array dinamici.
```
for(i=0;i<100;i++)
{
	*(mat+i)=new int[100];
}
```
Inizializzazione matrice di interi con zero.
```
for(r=0;r<100;r++)
{
	for(c=0;c<100;c++)
	{
		mat[r][c]=0;
	}
}
```
Richiesta e inserimento stringa.
```
printf("Inserisci la tua parola\n");
gets(s);
i=Lunghezza(s);
l=s;
```
Conteggio della frequenza dei caratteri presenti nella stringa.
```
for(i=0;i<=255;i++)										 
{
	ch=i;
		
	int count= std::count(l.begin(), l.end(), ch);
		
	if(count!=0)
	{
		mat[r][0]=i;
		mat[r][N]=count;
		r++;
	}
}
```
Ordinamento matrice.
```
for(k=0;k<100;k++)
{
	for(j=0;j<N;j++)	
	{
		if (mat[j][N]<mat[j+1][N])
		{
			tempv=mat[j][N];
			tempc[0]=mat[j][0];
				
			mat[j][N]=mat[j+1][N];
			mat[j][0]=mat[j+1][0];
				
			mat[j+1][N]=tempv;
			mat[j+1][0]=tempc[0];
			tempc[0]=0;
		}
	}	
}
```
Shift orizzontale verso destra di N caratteri quali presenti nella riga superiore.
```
for(i=0;i<shift;i++)										
{
	for (j=N-1;j>0;j--)
	{
		mat[max][j]=mat[max][j-1];
	}
	mat[max][i]=0;
}
```
Shift verticale
```
for(i=0;i<=98;i++)										
{
	if(mat[max][i]!=0 && mat[max-1][i]==0)
	{
		mat[max-1][i]=mat[max][i];
	}
}
```
Somma valori dei caratteri sommati
```
mat[max-1][N]=mat[max-1][N]+mat[max][N];
```
Azzeramento ultima riga
```
for(i=0;i<=99;i++)										
{
	mat[max][i]=0;
}
```
Stampa matrice a video
```
for(r=0;r<max;r++)
{
	for(c=0;c<99;c++)
	{
		if(mat[r][N]!=0 && mat[r][c]!=0)
		{
			printf("'%c'", mat[r][c]);
		}
	}
		
	if(mat[r][N]!=0)
	{
		printf(" -> %d\n", mat[r][N]);
	}
}
```