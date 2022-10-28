Decodifica dell'array di bit
```
void decodepar(Nodo *f, char *stringa)
{
	int i=0;
	do
	{
		if(stringa[i]=='0')
		{
			f=f->sx;
			printf("%c", f->lett);
			f=p[0];
		}
		else if(stringa[i]=='1')
		{
			if(f->dx!=NULL)
			{
				f=f->dx;
				if(f->lett!=(char)3)
				{
					printf("%c", f->lett);
					f=p[0];
				}
			}
		}
		i++;
	} while(stringa[i]!='\0');
	
}
```