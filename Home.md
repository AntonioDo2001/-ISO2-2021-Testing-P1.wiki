# PRÁCTICA TESTING 2021-2022 PRIMER PROBLEMA
## OBJETIVO
En esta práctica se nos pedía realizar a nuestro ejercicio seleccionado en el segundo trabajo teórico el testing, realizando un código y utilizar las herramientas Junit, JaCoCo y Surefire en el eclipse mediante un archivo Maven
## REALIZACIÓN
Para poder realizar la práctica había que instalar previamente los diferentes pluggins que se requerían, que para ello, se tenían que añadir al archivo pom.xml, tanto en la parte de la build como en la de reporting.

Tras esto, se crea un archivo Maven, el cuál nosotros le llamamos ejercicio1. Las clases que nosotros vamos a utilizar las ubicamos en la carpeta src/main/java. Consta de un main, que va a ser ejercicio1, donde vamos a tener las distintas comprobaciones que se nos pide, y otras clases con las cuales vamos a tener las variables con las que trabajamos, que son Clima, Espacio y Persona. Una vez que ya tenemos definido nuestras variables y operaciones, se realiza los distintos test para poder alcanzar la cobertura que se nos pide, que esto se realizará en la carpeta src/test/java.

Posteriormente, tras tener realizadas las clases como los test, se hacen los informes del Jaccoco y del surfire en el index.html, en la carpeta target/site


## INFORMES
Aqui se muestran los niveles de cobertura, que aunque no hayan sido del 100%, han sido bastante altos
### INFORME SURFIRE
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/surfire1.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/surfire2.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/surfire3.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/surfire4.png)

### INFORME JACOCO
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoGlobal.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoSeparado.png)
#### **ejercicio1.java**
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/Ejercicio1Codigo1.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/Ejercicio1Codigo2.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/Ejercicio1Codigo3.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoEjercicio1.png)
#### **persona.java**
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/PersonaCodigo.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoPersona.png)
#### **clima.java**
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/ClimaCodigo.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoClima.png)
#### **espacio.java**
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/EspacioCodigo.png)
![alt text](https://github.com/AntonioDo2001/-ISO2-2021-Testing-P1/blob/main/capturas/JacocoEspacio.png)