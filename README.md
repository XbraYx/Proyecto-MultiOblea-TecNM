# Proyecto MultiOblea TecNM

Diseño de circuitos con TFT de óxido, antenas y capacitores para el proyecto multioblea, con las tecnologías de CIDESI y del IPN.

## Compuerta NAND con TFT de a-IGZO

Compuerta NAND con dos TFT tipo n en serie (pull-down) y una resistencia de pull-up hecha con la capa de IGZO, diseñada con la tecnología IPN-TFTn (CNMN-IPN).

![Layout de la compuerta NAND](img/nand_layout.png)

| Característica | Valor |
|---|---|
| Transistores | 2 TFT de canal n, W = 200 µm, L = 40 µm |
| Pull-up | Resistencia de IGZO de aproximadamente 1 MΩ |
| Área | 5 × 5 mm² |
| Interconexiones | Molibdeno y cromo, con vías en Al₂O₃ |
| Terminales | VCC, GND, IN1, IN2, OUT |

| IN1 | IN2 | OUT |
|---|---|---|
| 0 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

### Flujo

Esquemático → layout en KLayout → DRC → LVS y extracción de netlist → modelo SPICE → simulación en LTspice.

En simulación, la compuerta mostró transiciones lógicas estables con alimentación de -5 V a 5 V y frecuencias de hasta 5 kHz.

Este trabajo se preparó como póster para el XIX International Conference on Surfaces, Materials and Vacuum (XIX-ICSMV).

## Contador de 3 bits con TFT

Contador de 3 bits implementado con 10 TFT. Por las características de estos transistores, algunos se usan como acoplamiento o como resistencias de valor muy alto para que el circuito funcione.

![Layout del contador](img/contador_layout.png)

## Resonador RLC y oscilador (tecnología CIDESI de 20 µm)

Objetivo: validar la fabricación local de estructuras RLC, usadas como equivalente de un cristal de cuarzo en un oscilador con amplificador operacional. Capacitores e inductores se diseñaron con apoyo de un script propio en Ruby.

| Valor simulado | |
|---|---|
| Inductancia serie (Ls) | 2.21 mH |
| Capacitancia serie (Cs) | 100 fF |
| Capacitancia paralelo (Cp) | 250 pF |
| Resistencia serie (R) | 10 Ω |
| Resonancia serie | aproximadamente 10.7 MHz |
| Amplificador propuesto | OPA355 |

La caracterización en laboratorio queda como trabajo por reportar.

Proyecto de la materia Amplificadores Operacionales (TESE, 2025), realizado con Daniel Cruz Salinas y Zoé Dana Itzel Ramírez Galaviz.

## Autor

Erik Leonel González Benítez
