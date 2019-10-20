# Resuelva las expresiones, una por una, en orden de precedencia. Subraye en cada línea la expresión que ha de resolverse.
### 48 + 25 × 10 ÷ 4 + 5
    48 + 250 ÷ 4 + 5
    48 + 62.5 + 5
    115.5
### 50 ÷ 5 > 30 ∨ 2 = 2
    10 > 30 ∨ 2 = 2
    false   ∨ 2 = 2
    false   ∨ true
    true
### (20 + 30) ÷ (10 × (4÷2))
    50 ÷ (10 × 2)
    50 ÷ 20
    2.5
### ¬(False ∨ True)
    ¬(True)
    ¬ True
     False
### ¬(“a”=“A”∨(20 × 30 × 50 > 10 × 40)∧(30 ^ 2 > 15 ^ 4))
    ¬(“a”=“A”∨(30000 > 400)∧(900 > 50625))
    ¬(True)∧(Falso)
    ¬(Falso)
     True

# Represente, utilizando los operadores y los símbolos de lógica simbólica, las expresiones que se proponen.

### MontoCompra es igual a PrecioProducto multiplicado por el PrecioUnitario, menos el MontoDescuento que se haya autorizado.
MontoComp = (PreProducto × PreUnitario) - MontotDesc 

### AutorizacionCredito sólo es posible si MontoCompra es menor que CreditoDisPonible.
AutorCre ⟷ MontoComp < CreDisp

### RechazoCreito es lo contrario a AutorizacionCredito.
RechazoCre = ¬ AutorCre 

   
