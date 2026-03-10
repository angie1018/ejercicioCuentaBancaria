# Diagrama de clases

```mermaid
classDiagram
    class Cuenta {
        -int numeroConsignacion
        -float saldo
        -int numeroRetiros
        -float tasaAnualPorcentaje
        -float comisionMensual
        +Cuenta()
        +Cuenta(float saldo, float tasaAnualPorcentaje)
        +int getNumeroConsignacion()
        +float getSaldo()
        +int getNumeroRetiros()
        +float getTasaAnualPorcentaje()
        +float getComisionMensual()
        +void setComisionMensual(float comisionMensual)
        #void setSaldo(float saldo)
        #void aumentarConsignacion()
        #void aumentarRetiros()
        +void consignar(float cantidad)
        +void retirar(float cantidad)
        +void calcularInteresMensual()
        +void extractoMensual()
        +void imprimir()
    }

    class CuentaAhorros {
        +boolean activa
        +CuentaAhorros(float saldo, float tasaAnualPorcentaje)
        +void consignar(float cantidad)
        +void retirar(float cantidad)
        +void extractoMensual()
        +void imprimir()
    }

    class CuentaCorriente {
        -float sobregiro
        +CuentaCorriente(float saldo, float tasaAnualPorcentaje)
        +float getSobregiro()
        +void retirar(float cantidad)
        +void consignar(float cantidad)
        +void extractoMensual()
        +void imprimir()
    }

    Cuenta <|-- CuentaAhorros
    Cuenta <|-- CuentaCorriente
```
