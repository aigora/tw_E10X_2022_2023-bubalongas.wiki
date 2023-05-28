¡Bienvenidos a la wiki de tw_E10X_2022_2023-bubalongas!

# Índice
## 1. Creación de estructuras
## 2. Recogida de datos
## 3. Menús
## 4. Funciones
## 5. Transcripción


***
Haz clic aquí para ver el diagrama de flujo:
[Diagrama de flujo](https://drive.google.com/file/d/1pM_S8W6L4p42ITkfvAM0arp7a-VRtvVp/view?usp=sharing)
***

## 1. Creación de estructuras
Para recoger toda la información del archivo _.csv_ nos hemos decantado por crear las siguientes estructuras:

```
typedef struct{
	char mes[10];
	int anyo; 
}date;

typedef struct{
	char tipo[50];
	float magnitud;
	date fecha; 
}generacion_2122;
```
El nombre de la estructura principal es generacion_2122 y tiene como elementos: Una cadena de caracteres donde ira el nombre del tipo de energía, una variable real llamada magnitud donde va la cantidad de GWh generada y otra estructura llamada date que contiene una cadena con el mes y un entero con el año.
Con esto creamos una matriz de la estructura con las dimensiones de la tabla Excel:
Con 18 filas (tipos) y 24 columnas (meses de 2021 y 2022).

```
#define NUM_FILAS 18
#define NUM_COLUMNAS 24

generacion_2122 generacion[NUM_FILAS][NUM_COLUMNAS];
```

## 2. Recogida de datos
### Uso de librería "locale.h"
Para la recogida de datos nos ha sido muy útil la librería _locale.h_ ya que el archivo a leer estaba en español. De dicha librería hemos utilizado la función _setlocale(LC_CTYPE,"spanish")_ para leer correctamente las palabras con acento y la función _setlocale(LC_NUMERIC, "spanish")_ para no tener problemas al leer números reales que tengan comas como separador decimal.

```
#include <locale.h>
setlocale(LC_CTYPE,"spanish");
setlocale(LC_NUMERIC, "spanish");
```
### Lectura del archivo _.csv_
Lo primero que debemos hacer es abrir el archivo con el procedimiento habitual, cuyo nombre es "ProyectoInforREE.csv". 

Para acceder a los datos que nos interesan primero tenemos que saltarnos las primeras 4 líneas ya que son títulos e información que no nos interesa, como tampoco no interesan los 6 primeros caracteres de la 5ª fila.
Y lo haremos con el siguiente código:
```
  while (fscanf(pf, "%c", &x) != EOF)
  {
	if (x == '\n') 
	    ++nLineas;
	if (nLineas==4)
	    break;
  }

  while (i<6) // Código para saltarnos los 6 primeros caracteres de la quinta fila.
  {
	fscanf(pf, "%c", &x);
	i++;
  }
```
En la primera línea encontramos las fichas de los datos (mes y año) como dichos datos están de la forma _"ene-21;"_ pondremos en el fscanf "%[^-]-%i;" de tal manera que la primera cadena, que se leerá hasta el guion, se almacenará en primera fila y la columna que corresponda de la matriz estructura de igual manera con el año almacenándolo en la parte de la estructura del año que es de tipo entero.
```
  i=0;
  while (i<24)
  {	
	fscanf(pf, "%[^-]-%i;", generacion[0][i].fecha.mes, &generacion[0][i].fecha.anyo);
	i++;
  }
```
Una vez tenemos los datos almacenados en la primera fila de la matriz necesitamos copiarlos para las demás filas, y eso lo haremos con los siguientes bucles:

```
  for(i=0; i<24; i++)
  {
	for(j=0; j<18; j++)
	{
		strcpy(generacion[j][i].fecha.mes, generacion[0][i].fecha.mes); 
	}
  }

  for(i=0; i<24; i++)
  {
	for(j=0; j<18; j++)
	{
		generacion[j][i].fecha.anyo = generacion[0][i].fecha.anyo;
	}
  }
```
En el resto de líneas del archivo tenemos primero el tipo de generación (lo recogeremos como una cadena) y después las magnitudes de cada mes (lo recogeremos como números reales fácilmente). Para que el programa funcione correctamente deberemos añadir un fscanf para que lea el salto de línea y no se descuadre la siguiente lectura.
Aquí el código utilizado:
```
  i=0;
  
  while (i<18)
  {
	fscanf(pf, "%[^;]", generacion[i][0].tipo);
	for(j=0; j<24; j++)
	{
		fscanf(pf, ";%f", &generacion[i][j].magnitud);
	}	
	fscanf(pf, "%c", &x);
	i++;
  }
```
De manera similar a como lo hacíamos con las fechas tenemos que copiar en este caso los datos de los tipos de generación en el resto de columnas:
```
  for(i=0; i<18; i++)
  {
	for(j=0; j<24; j++)
	{
		strcpy(generacion[i][j].tipo, generacion[i][0].tipo);
	}
  }
```

## 3. 