# 3.10.1 Condicionales
## 1. Escriba instrucciones Si-Sino apropiadas para cada una de  las  siguientes   condiciones:
### A)
    INICIO
     ang,i(0_n)
     ang<-0
     << escriba los grados del triangulo
     >> ang
     Si (ang==90) entonces
     << el angulo es recto
     sino
     <<el angulo no es recto
     FIN-SI
    FIN
### B)
    INICIO
      temp,d(n-n)
      temp<-0
      << escriba temepratura
      >> temp
      Si (temp>100)entonces
      << arriba del punto de ebullicion
      sino
      << no esta en el punto de ebullicion
      FIN-SI
     FIN
### C)
    INICIO
     n, sumpos, sumneg, i(0-n)
     n<-0, sumpos<-0, sumneg<-0
     <<Ingrese el 1er numero
     >>n
     <<Ingrese el 2do numero
     >>sumpos
     <<Ingrese el 3er numero
     >>sumneg
     Si(n>0)entonces
     n<-n+sumpos
     SiNo
     n<-n+sumneg
     Fin-si
    FIN
### D)
    INICIO
     p, d(0-n)
     flag, i(0-1)
     p<-0, flag<-0
     <<Ingrese el valor de la pendiente
     >>p
     Si(p<0.5)entonces
     flag<-0
     SiNo
     flag<-1
     FIN-SI
    FIN
### E)
    INICIO
     edad, i(0-1)
     <<Ingrese su edad 
     >> edad
     si (edad>=18)entonces
     << es mayor de edad
     sino
     << es menor de edad
     FIN-SI
    FIN
### F)
    INICIO
     genero, x(1)
     genero<-0
     <<"Ingrese su genero (F) si es Mujer y (M) si es Hombre"
     >>genero
     Si(genero==f)
     <<Es mujer
     sino
     <<Es hombre
     FIN-SI
    FIN
### G)
    INICIO
     v1, v2, a, b, aprox, d(0-n)
     v1<-0, v2<-0, a<-0.001, b<-0, aprox<-0
     <<Ingrese el voltio 1
     >>v1
     <<Ingrese el voltio 2
     >>v2
     b<-v1-v2
     Si(b<a)entonces
     aprox<-0
     sino
     aprox<-((voltio1-voltio2)/2)
     FIN-SI
    FIN 
### H)
    INICIO
     fre, i(0-n)
     fre<-0
     <<"Ingrese la frecuencia"
     >>fre
     Si(fre>60)entonces
     <<La frecuncia es demasiado alta
     FIN-SI
    FIN 
### I)
    INICIO
     t1, t2, error, a, d(0-n)
     1<-0, t1<-0, t2<-0, a<-0
     <<ingrese la primera temperatura
     >>t1
     <<ingrese la segunda temperatura
     >>t2
     a<-(t1-t2)
     Si(a>2.4)entonces
     error<-((t1-t2)*0.01)
     FIN-SI
    FIN
### J)
    INICIO
     teorico, experimental, error, a, d(0-n)
     teorico<-0, experimental<-0, error<-0, a<-0
     <<"Ingrese teorico"
     >>teorico
     <<"Ingrese experimental"
     >>experimental
     a<-(teorico-experimental)
     Si(a>5)entonces
     error<-((teorico-experiemntal)*100)
     FIN-SI
    FIN
### K
    INICIO
     x, y, z, p, i(0-n)
     x<-0, y<-0, z<-0, p<-0
     <<Ingrese el valor de x
     >>x
     <<Ingrese el valor de y
     >>y
     <<Ingrese valor de z
     >>z
     Si(x<y)entonces
       Si(z<20)entonces
       <<"Ingrese el valor de p"
       >>p
       FIN-SI
     FIN-SI
    FIN

### L)
    INICIO
     d, t, i(0-n)
     d<-0, t<-0
     <<"Ingrese el valor de la distancia"
     >>d
     Si(d>20)&&(d<35)entonces
     <<Ingrese el valor de tiempo
     >>t
     FIN-SI
    FIN
## 2. Haga un algoritmo que dada una fecha entre 01/01/1990 al 31/12/2010, determine si es correcta o incorrecta.

### INICIO
    dia, i(1-31)
    mes, i(1-12)
    año, i(1990-2010)
    dia<-0, mes<-0, año<-0
    <<"Ingrese el dia"
    >>dia
    <<"Ingrese el mes"
    >>mes
    <<"Ingrese el año"
    >>año
    Si(dia<=31)entonces
      Si(mes<=12)entonces
        Si(mes ==2)entonces
          Si(dia <=28)entonces
            Si(año % 4 ==0)entonces
              Si(año>=1990)&&(año>=2010)entonces
              <<"La fecha ingresada es correcta"
              sino
                <<"La fecha ingresada es incorrecta"
              FIN-SI
            FIN-SI
            sino
              <<"La fecha ingresada es incorrecta"
          FIN-SI
          sino
            <<"La fecha ingresada es incorrecta"
        FIN-SI
        sino
          <<"La fecha ingresada es incorrecta"
      FIN-SI
      sino
        <<"La fecha ingresada es incorrecta"
     FIN-SI
     sino
       <<"La fecha ingresada es incorrecta"
   FIN-SI
### FIN
## 3.Haga un algoritmo que dado dos nu ́meros determine si uno es divisor del otro.
### INICIO
    a, b, i(0-n)
    a<-0, b<-0
    <<Ingrese primer numero
    >>a
    <<Ingrese segundo numero
    >>b
    Si(a MOD b =0)entonces
      <<"El numero "+a, "si es divisible para: "+b
      sino
        <<"El numero "+a, "no es divisible para: "+b
    FIN-SI

###FIN
## 4.Escriba un algoritmo para calcular el valor de la presion en libras por pulgada cuadrada (psi) de una onda descrita.

### INICIO
     t, i(1-60)
     p, d(0-n)
     t<-0, p<-0
     <<"Ingrese el tiempo"
     >>t
     Si(t<=35)entonces
       p<- 0.46*t
       <<"La presion es: "+p
      sino
       p<- (0.19*t)+(9.45)
       <<"La presion es: "+p
     FIN-SI
### FIN
## 5.Construya un algoritmo que reciba como datos de entrada tres nu ́meros ente- ros, y regrese como dato de salida un mensaje que diga si esos tres nu ́meros enteros pueden ser las medidas de los lados de un triangulo rectangulo.

### INICIO
    a, b, c, d, d(0-n)
    a<-0, b<-0, c<-0, d<-0
    <<ingrese el valor de a
    >>a
    <<Ingrese el valor de b
    >>b
    <<Ingrese el valor de c
    >>c
    d<- rc((a^2)+(b^2))
    Si(c=d)entonces
      <<"Si pueden ser las medidas de los lados de un triangulo rectangulo"
     sino
       <<"No pueden ser las medidas de los lados de un triangulo rectangulo"
    FIN-SI

### FIN
## 7.Escriba un algoritmo que le pida al usuario que introduzca dos nu ́meros. 
### INICIO
    a, b, i(0-n)
    a<-0, b<-0
    <<Ingrese el primer numero
    >>a
    <<Ingrese el segundo numero
    >>b
    Si(a>b)entonces
      <<El primer numero es mayor
     SiNo
       <<El primer numero es menor
    FIN-SI
### FIN
## 8.La tolerancia de componentes cr ́ıticos en un sistema se determina por la aplicacion.
### INICIO
    tolerancia, i(0-n)
    tolerancia<-0
    <<"Ingrese la tolerancia"
    >>tolerancia
    si(tolerancia<0.1)entonces
      <<exploracion espacial
    Fin_Si
    Si(tolerancia>=0.1)&(tolerancia<1)entonces
      <<grado militar
    Fin_si
    si(tolerancia>=1)&&(tolerancia<10)entonces
      <<grado comercial
    FIN-SI
    Si(>=10)entonces
      <<Grado juguete
    FIN-SI
### FIN
## 10.Escriba un programa que lea tres enteros y emita un mensaje que indique si estan o no en orden numerico.
### INICIO
    a, b, c, i(0-n)
    a<-0, b<-0, c<-0
    <<"Ingrese el valor de a"
    >>a
    <<"Ingrese el valor de b"
    >>b
    <<"Ingrese el valor de c"
    >>c
    Si(b>a)entonces
      Si(c>b)etonces
        <<"Los numeros estan en orden"
      sino
        <<"Los numeros estan en desorden"
      FIN-SI
      sino
        <<"Los numeros estan en desorden"
    FIN-SI
### FIN
## 14.Escriba un algoritmo que clasifique un entero le ́ıdo del teclado de acuerdo a
los siguientes puntos:
###     INICIO
	definir n,i(o-n)
        n<-0
	<< "ingrese el valor de n";
	>>leer n;
	si (n>30)O(n<0)Entonces
	  Escribir "El numero es corresponde a la categoria A";
	SiNo
	  si (n % 2 !=0) O (rc(n*n)=n) O (n % 2 =0)Entonces
		Escribir "El numero es corresponde a la categoria B";
		SiNo
		si (n=0) O (n=1)Entonces
		  Escribir "El numero es corresponde a la categoria C";
		FinSi
	   FinSi
	FinSi
###     FIN
## 17.El costo de inscripcion en un concurso de Algoritmia es de 100 000 pesos por inscripcion de la universidad m ́as 5 000 pesos por cada alumno participante. Si la universidad se inscribe con al menos 250 participantes, no se cobran los 100 000 pesos de inscripcion del colegio. 
### INICIO
    alum, precio i(1-n)
    alum<-0, precio<-0
    <<"Ingrese la cantidad de alumnos"
    >>alum
    Si(alum>250)
    precio<-alum*5000
    <<"El precio seria de: "+precio
    SiNo
    precio<-(10000+(alum*5000))
    <<"El precio seria de: "+precio
    FIN-SI

### FIN
## 18.Haga un programa que reciba como entrada tres numeros y diga si hay alguno que sea multiplo de los otros dos.
### INICIO
	n1,n2,n3 i,(0-n);
        n1<-0,n2<-0,n3<-0
	Escribir "escriba primer numero";
	leer n1;
	Escribir "escriba segundo numero";
	leer n2;
	Escribir "escriba tercer numero";
	leer n3;
	si (n1 mod n2=0 )O (n1 mod n3 = 0) Entonces
		Escribir "los numeros son multiplos de: ",n1;
	SiNo
		si(n2 mod n3 =0) O(n2 mod n1 = 0) Entonces
			Escribir "los numeros son multiplos de:",n2;
		SiNo
			si (n3 mod n1 =0) O(n3 mod n2 = 0) Entonces
				Escribir "los numeros son multiplos de: ",n3;
			SiNo
				Escribir "no son multiplos";
			FinSi
			
			
			
		FinSi
		
	FinSi
### FIN
