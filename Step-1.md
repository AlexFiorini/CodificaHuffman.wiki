[Testo esercizio](https://docs.google.com/document/d/1urZs9q0AfV89-GRBAMODZaGYcn4i3K5XobsqYbScZYg)

Il compito dello step 1 era quello che, ricevuta una stringa in ingresso il programma doveva costruire e stampare a video le matrici delle frequenze dei caratteri presenti nella stringa.

Questa funzione permette di calcolare la lunghezza della stringa ricevuta in ingresso.
`int Lunghezza (char s[100])<br/>
{<br/>
	int i;<br/>
	i=0;<br/>
	do<br/>
	{<br/>
		i++;<br/>
	}while(s[i]!='\0');<br/>
	return i;<br/>
}`

Inizializzazione di un array di puntatori
`int **mat=new int *[100];`