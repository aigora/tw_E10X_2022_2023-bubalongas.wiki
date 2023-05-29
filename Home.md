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

## 3. Menús

Para comenzar a dar un poco de forma a nuestro trabajo, comenzamos con la creación de los menús, estos permitirán al usuario decidir cómo realizar el estudio estadístico. En primer lugar se presenta un menú que permita escoger entre realizar el estudio por fecha o por tipo de generación eléctrica, se anuda con otros dos menús. Si se escoge por tipo de generación eléctrica, aparece un menú que da a escoger entre el tipo de generación. Por otro lado, si se escoge por fecha de generación, se anuda a un segundo menú en el que nos dejará elegir entre el año que queremos estudiar. Una vez escogido el año que deseamos estudiar se nos abrirá un tercer menú que nos permitirá optar entre los diferentes meses del año. Cabe destacar que todos los menús tienen la opción de volver al menú anterior o por ende terminar el estudio con la opción 'salir' en el primero de estos:

```
printf("ESTE PROGRAMA TIENE LA FUNCIÓN DE REALIZAR UN AMPLIO ESTUDIO ESTÍDISTICO CON RESPECTO A LOS VALORES RECOGIDOS POR LA RED ELÉCTRICA ESPAÑOLA ENTRE EL AÑO 2021 Y 2022. \n");
  printf("Para comenzar con el estudio, por favor escoja entre las siguientes opciones:\n");
  printf("1. Tipo de generación eléctrica.\n");
  printf("2. Fecha de generación.\n");
  printf("3. Salir.\n");
  scanf("%d", &op);
  system("cls");
  
  switch(op){
  	
	case 1:
	do{
  		printf("¿Qué tipo de generación desea estudiar?\n");
  		printf("1. Hidráulica\n");
  		printf("2. Turbinación bombeo\n");
  		printf("3. Nuclear\n");
  		printf("4. Carbón\n");
  		printf("5. Fuel+Gas\n");
  		printf("6. Motores Diesel\n");
  		printf("7. Turbnina de gas\n");
  		printf("8. Turbina de vapor\n");
  		printf("9. Ciclo combinado\n");
  		printf("10. Hidroeólica\n");
  		printf("11. Eólica\n");
  		printf("12. Solar fotovoltaica\n");
  		printf("13. Solar térmica\n");
  		printf("14. Otras reonvavbles\n");
  		printf("15. Cogeneración\n");
  		printf("16. Residuos no renovables\n");
  		printf("17. Residuos renovavles\n");
  		printf("18. VOLVER ATRÁS\n");
  		scanf("%d", &letra);
  		
  		switch(letra)
		  	{
  			case 1:
  				break;
  			case 2:
  				break;
  			case 3:
  				break;
  			case 4:
  				break;
  			case 5:
  				break;
  			case 6:
  				break;
  			case 7:
  				break;
  			case 8:
  				break;
  			case 9:
  				break;
  			case 10:
  				break;
  			case 11:
  				break;
  			case 12:
  				break;
  			case 13:
  				break;
  			case 14:
  				break;
  			case 15:
  				break;
  			case 16:
  				break;
  			case 17:
  				break;
  			case 18:
  				break;
  			default:
  				system("cls");
            	printf("Opción no válida. Por favor seleccione una opción válida.\n");
            	break;
  			}
	}while(letra!=18);
  		
  	break;
  
  	case 2:
  	do{
	  
  		printf("Escoja el año que quiera estudiar:\n");
  		printf("1. 2021\n");
  		printf("2. 2022\n");
  		printf("3. VOLVER ATRÁS\n");
  		scanf("%d", &ano);
  		system("cls");
		  
		  switch(ano){
  			
			case 1:
				printf("Ahora escoja el mes en el que desea realizar el estudio\n");
				printf("1. Enero\n");
				printf("2. Febrero\n");
				printf("3. Marzo\n");
				printf("4. Abril\n");
				printf("5. Mayo\n");
				printf("6. Junio\n");
				printf("7. Julio\n");
				printf("8. Agosto\n");
				printf("9. Septiembre\n");
				printf("10. Octubre\n");
				printf("11. Noviembre\n");
				printf("12. Diciembre\n");
				int mes;
				scanf("%d", &mes);
				
				switch(mes){
		  			case 1:
		  				break;
		  			case 2:
		  				break;
		  			case 3:
		  				break;
		  			case 4:
		  				break;
		  			case 5:
		  				break;
		  			case 6:
		  				break;
		  			case 7:
		  				break;
		  			case 8:
		  				break;
		  			case 9:
		  				break;
		  			case 10:
		  				break;
		  			case 11:
		  				break;
		  			case 12:
		  				break;
					}
			break;
  			
			case 2:
				printf("Ahora escoja el mes en el que desea realizar el estudio\n");
				printf("1. Enero\n");
				printf("2. Febrero\n");
				printf("3. Marzo\n");
				printf("4. Abril\n");
				printf("5. Mayo\n");
				printf("6. Junio\n");
				printf("7. Julio\n");
				printf("8. Agosto\n");
				printf("9. Septiembre\n");
				printf("10. Octubre\n");
				printf("11. Noviembre\n");
				printf("12. Diciembre\n");
				int mes2;
				scanf("%d", &mes2);
				
				switch(mes2){
		  			case 1:
		  				break;
		  			case 2:
		  				break;
		  			case 3:
		  				break;
		  			case 4:
		  				break;
		  			case 5:
		  				break;
		  			case 6:
		  				break;
		  			case 7:
		  				break;
		  			case 8:
		  				break;
		  			case 9:
		  				break;
		  			case 10:
		  				break;
		  			case 11:
		  				break;
		  			case 12:
		  				break;
					}	
			case 3:
				break;
			default:
				system("cls");
            	printf("Opción no válida. Por favor seleccione una opción válida.\n");
            	break;
  	}
    }while(ano!=3);
  	break;
	default:
		system("cls");
        printf("Opción no válida. Por favor seleccione una opción válida.\n");
    	break;
        
	}
```
Los menús siguen una estructura muy simple. Muestran por pantalla las opciones a escoger para el usuario, para ello hemos utilizado la función _printf()_; luego recoge una variable entera _(int)_ con la función _scanf()_, este dato será el encargado de escoger la opción del menú, este cuenta con una estructura _switch-case_, es decir, sigue una estructura _switch(int)-case int_.
Los menús están dentro de la función _do-while_, esta indicará al usuario si ha introducido un dato erróneo, pidiendo al usuario que introduzca de nuevo el dato. Por último hemos utilizado la función _system("cls")_, está hace un _clean screen_ (limpiar pantalla) en el terminal.

### Uso de funciones _void_ para menú:
Para el último de los menús decidimos crear dos funciones _void_. El principal objetivo de esto fue 'la economía de líneas'. En este menú permite elegir al usuario la función estadística a realizar, que quedaría de la siguiente manera:
```
  printf("Para comenzar con el estudio, por favor escoja entre las siguientes opciones:\n");
  printf("1. Tipo de generación eléctrica.\n");
  printf("3. Salir.\n");
  scanf("%d", &op);
  system("cls");
  
  switch(op){
  	
	case 1:
	do{
  		printf("¿Qué tipo de generación desea estudiar?\n");
  		printf("1. Hidráulica\n");
                scanf("%d", &letra);      
                        switch(letra)
		  	{
  			case 1:
                                operacionesfilas(generacion, 0, ptranscrip);
  				break;
                        }
        }


void operacionesfilas(generacion_2122 generacion[][NUM_COLUMNAS], int tipo, FILE *ptranscrip)
{
	int op2;
	system("cls");
  do{
	printf("¿Qué tipo de estudio estadístico desea hacer? \n");
	printf("1. Media\n");
	printf("2. Moda\n");
	printf("3. Hallar maximo\n");
	printf("4. Hallar minimo\n");
	printf("5. Sumatorio\n");
	printf("6. Mediana\n");
	printf("7. Varianza\n");
	printf("8. Desviación típica\n");
	printf("9. Ordenar de mayor a menor\n");
	printf("10. Ordenar de menor a mayor\n");
	printf("11. VOLVER ATRÁS\n");
	scanf("%i", &op2);
	
	switch(op2)
	{
		case 1:
			columnas=24;
			mediatipo(generacion, tipo, columnas, ptranscrip);
			break;
		case 2:
			
			break;
		case 3:
			
			break;
		case 4:
			
			break;
		case 5:
			
			break;
		case 6:
			
			break;
		case 7:
			
			break;
		case 8:
			
			break;
		case 9:
			
			break;
		case 10:
			
			break;
		case 11:
			system("cls");
			break;
		default:
			system("cls");
			printf("Opción no válida. Por favor seleccione una opción válida.\n");
			break;
	}	
  }while (op2!=11);
}
```

## 4. Funciones

En cada uno de los casos de la función _void operacionesfilas()_ se llama a una función que hemos introducido en una librería en un _archivo.h_, llamada 'LibreriaBubalongas.h'.

```
#include "LibreriaBubalongas.h"
```

esta libreria nos ha permitido ahorrar espacio en el archivo main y nos ha permitido tener un llamamiento de llamadas mas efectivo.

Nuestro programa funciona de tal manera que permite al usuario elegir si quiere hacer sus estudios estadisticos por año y mes o por tipo de energia, por lo tanto las funciones estan repetidas en la libreria pero modificadas para que pudieran operar por filas o por columnas, ya que las dimensiones no eran iguales.

A continuacion explicaremos las funciones que operaban por filas para evitar redundancia.
### MEDIA
Esta funcion recopila

