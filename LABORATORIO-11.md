# EJERCICIO 1:Se desea realizar una miniespecificacion que escriba los nombres de los días de la semana en función del valor de una variable DIA introducida por teclado. 

### INICIO

     dia i(0-n)
     dia<-0
     <<"Ingrese un numero del (1-7) para indicar que dia de la semana desea"
     >>dia
     Dependiendo De(dia)
       case 1:
         <<"Lunes"
       Fin_O1
       case 2:
         <<"Martes"
       Fin_O2
       case 3:
         <<"Miercoles"
       Fin_O3
       case 4:
         <<"Jueves"
       Fin_O4
       case 5:
         <<"Viernes"
       Fin_O5
       case 6:
         <<"Sabado"
       Fin_O6
       case 7:
         <<"Domingo"
       Fin_O7

       Default:
       <<"El numero ingresado esta fuera del rango establecido"
     Fin_DependiendoDe

### FIN
# EJERCICIO 2: Realice una miniespecificación que permitan determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:

* Paquete A. Si recibe $50,000 o más se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.
* Paquete B. Si recibe menos de $50,000 pero más (o igual) de $20,000, se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.
* Paquete C. Si recibe menos de $20,000 pero más (o igual) de $10,000, se comprará dos pares de zapatos, tres camisas y tres pantalones.
* Paquete D. Si recibe menos de $10,000, se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.

### INICIO

     dinero d(0-n)
     dinero<-0
     <<"ingrese la cantidad de dinero"
     >> dinero
     si (dinero >= 50000 ) entonces
      <<"La cantidad de dinero que dispone es de : "+dinero+."podra comprar una 
         televisión, un modular,3 pares de zapatos, 5 camisas y 5 pantalones."
     Fin_si
     si (dinero < 50000 && dinero >= 20000)entonces
      <<"La cantidad de dinero que dispone es de :"+dinero+" podra comprar una 
     grabadora, tres pares de zapatos, cinco camisas y cinco pantalones."
     Fin_si
     si (dinero > 20000 && dinero dinero >= 10000 ) entonces
      <<"La cantidad de dinero que dispone es de :"+dinero+" podra comprar  dos 
     pares de zapatos, tres camisas y tres pantalones."
     Fin_si
     si (dinero < 10000) entonces
      <<"La cantidad de dinero que dispone es de :"+dinero+" podra comprar un 
      par de zapatos, dos camisas y dos pantalones.
     Fin_si
### FIN

