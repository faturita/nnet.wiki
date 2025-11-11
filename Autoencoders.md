Los autoencoders son redes neuronales feed forward donde la salida final de la red, es entrada para una segunda red, que pasa de menor cantidad de neuronas hasta la misma dimensión de la entrada original.  Se entranan de manera no supervisada, donde se pone el patrón de entradad como salida esperada de la red.
El chiste, es que al reducir las neuronas que quedan en las capas intermedias, en el espacio latente, se implementa un sistema de compresión, una vez que la red aprende todos los patrones.

En el libro de Herz ya se identifican como encoders auto-asociativos.  Su utilidad estaba muy enfocada en la capacidad de compresión, con un punto de vista muy de teoría de la información.

Tienen muchísimas utilidades, y son además uno de los mecanismos utilizados para hacer Generación.


El problema es el que está presentado en [1] y se denomina "Font Learning Problem": tengo la codificación de las 26 letras del alfabeto más algunos símbolos adicionales, con lo que armo 32 patrones.  Cada uno corresponde a una matriz de 5x7, binaria, representando cada simbolo.

**La idea 1 es construir un DEEP Autoencoder que lo comprima.  Quitando neuronas intermedias.**

**La idea 2 es ir agregando capas intermedias, teniendo cuidado en como entranar cada una.  Puedo hacer eso mismo llegando a 15 o 20 capas?**

**La idea 3 es la más interesante.  Posteriormente quiero llegar a 2 neuronas en una capa más intermedia.  Y sobre esas dos neuronas, armar el espacio latente, moverme a un lugar no visitado, y ver si la red me puede generar una nueva letra.**

Asumiendo que cada neurona me representa un bit, al menos con 5 neuronas debería poder cubrir este set completo.  La idea es entonces intentar llegar ahí.

* La red está compuesta por una sola capa oculta, con tanh (bx) como función de activación.  b es 'delta.li'.  * Todas las entradas a todas las neuronas tienen un bias de -1 fijo.  
* El parámetro 'delta.weight' es el learning factor, el eta.
* La inicialización de los pesos es uniforme entre [-1,1].

```
layer.size=2
layer.0=35
layer.1=10
layer.2=35
log.filename=autoencoder.log
log.input=input.dat
log.output=output.dat
pattern.filename=autoencoder.pattern.conf.image
reply.factor=4000000
accuracy=0.4
delta.li=0.05
delta.weight=0.01
momentum=0.7
rms.break=0.01
timeseed=1583150910
```

La actualización de la red es por "Vanilla Back Propagation" lo que representa elegir uno a uno los patrones al azar, calcular las salidas, retropropagar el error, calcular los dW y luego cambiar los valores de los pesos sinápticos.  

# 35x35x35

Primero arranco con una capa oculta de 35.  ¿Puedo representar con eso todos los patrones ?

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder1.png)

El Accuracy en la recuperación de los 32 patrones es 100%.  Se puede en 734240 pasos (RMS<0.01)

# 35x30x35
Saco 5 neuronas en la capa oculta.

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder2.png)

El Accuracy en la recuperación de los 32 patrones baja a 96% (le pifia uno).  Para que corte tuve que bajarle el (RMS<0.1)

```
layer.size=2
layer.0=35
layer.1=30
layer.2=35
log.filename=autoencoder.log
log.input=input.dat
log.output=output.dat
pattern.filename=autoencoder.pattern.conf.image
reply.factor=4000000
accuracy=0.4
delta.li=0.05
delta.weight=0.01
momentum=0.7
rms.break=0.1
timeseed=1583150910
```

## Fan-in Omega

Esta inicialización que se da en SIA es la tradicional de Hertz.  Consiste en inicializar los pesos entre [-1,1] uniforme y escalarlo por el el reciproco del cuadrado del fan-in (1/sqrt(fan-in)).

https://github.com/faturita/nnet/blob/23918ce5932c7e014b6e7c8baf7743df32f63cd9/src/layeredNNet.c#L326-L342

Con este toque efectivamente, converge, baja el RMS<0.01 y aprende todos los patrones en 859872 pasos.

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder2b.png)

# 35x20x35

Va bien.  Toma 2610208 pasos para llegar hasta RMS<0.01 y codea todos los patrones.

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder4.png)

# 35x15x35

Aumento un poco el beta de la tanh para que converja más rápido.

```
layer.size=2
layer.0=35
layer.1=15
layer.2=35
log.filename=autoencoder.log
log.input=input.dat
log.output=output.dat
pattern.filename=autoencoder.pattern.conf.image
reply.factor=8000000
accuracy=0.4
delta.li=0.2
delta.weight=0.01
momentum=0.7
rms.break=0.01
timeseed=1583150910
```

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder5.png)

Recupera 24/32, por lo que hay que mejorar !!!

## Heurísitica 1

Consiste en agregar ruído a los pesos sinápticos.

Si alcanza un millón de iteraciones, agregar ruído de U(0,0.1) a todos los pesos de la red.  Esto es similar a lo propuesto en [1].

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder6.png)

No mejora, de hecho empeora un poco.  Pero sí es claro que a la iteración un millón ya hay poco que hacer.

## Heurísitca 2

Per [2] cambio la salida deseada binaria para que se clave en -0.8 y 0.8 en vez de -1,1


![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder7.png)

Empeora 17/32.


## Heurística 3

Per [3] cambio el esquema de inicializacion según "Xavier initialization" (sic) que es: U(0, sqrt(6)/sqrt(fanin+fanout).

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder8.png)

Igual, 24/32.

## Batch

Cambio el código para que utilice actualización batch de la red.  Las entradas se seleccionan completas shuffleadas, se actualizan los cambios sobre los pesos que se actualizan completamente al finalizar el batch.

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder9.png)

Con este cambio, demora más, pero mejora a 29/32.  En varias corridas cambiando la semilla convergió completamente.  (La semilla queda fija siempre en todos los ejemplos para reproducirlos).

# 35x10x35

Achico la capa oculta a 10 neuronas.

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder3.png)

No puede bajar el RMS por debajo de 6, lo cuál da una recuperación efectiva de 13/32 patrones.

```
layer.size=2
layer.0=35
layer.1=10
layer.2=35
log.filename=autoencoder.log
log.input=input.dat
log.output=output.dat
pattern.filename=autoencoder.pattern.conf.image
reply.factor=4000000
accuracy=0.4
delta.li=0.05
delta.weight=0.01
momentum=0.7
rms.break=0.1
timeseed=1583150910
```

# 35x30x35

Reseteo el esquema y pruebo el método de Powel[5].  Lo que este método hace es estimar los pesos en base a un problema de minimización de la función del cálculo del error (rms).

![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder10.png)

Demora 301 segundos.

Lo bajo entonces rápido a 

# 35x15x35

que era el que me importaba ahora.

Demora 697 s, unos 10 minutos y acierta 30/32 patrones.

# 35x5x35

Incluso con el método de Powell no hay caso, y no es posible que la performance suba del 5/35 patrones.  

## Heurística 4

Cambio la función de activación por beta=2, beta tanh(2 * x).  Cambio también la función a minimizar por sqrt( sum ( error^2 ) ).

Da un poco mejor y alcanza 10/35, pero se clava asintóticamente y aún dandole más espacio al Powell (disminuyendo la tolerancia, buscando que sea más preciso) demora mucho y se mantiene dentro de esos valores.

# 35x5x35x35

Bien!!!! En 1767 s converge a menor de 0.01 de RMS y aprende los 32/32 patrones.  En algún punto la red estaba muy trabada con tan pocas capas.  Agregando más capas intermedias, puede encontrar de manera más precisa los pesos para que converja y además lo hace relativamente rápido. La capa de 35 posterior hace diferencia, no entiendo bien por qué razón. 

```
layer.size=3
layer.0=35
layer.1=5
layer.2=35
layer.3=35
log.filename=autoencoder.log
log.input=input.dat
log.output=output.dat
pattern.filename=autoencoder.pattern.conf.image
reply.factor=80000000
accuracy=0.4
delta.li=0.2
delta.weight=0.01
momentum=0.7
rms.break=0.01
timeseed=1583150910
```

Los parámetros del optimizador son         

```
        // t is tolerance, h step size.
        double t0 =				0.001;
        double h0 =				0.0001;
```
 
![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder11.png)

# 35x10x2x35

Bajandole a 2 no converje.  

# 35x10x2x10x35

Agrego una capa más y lo que se ve en principio es que demora mucho más cada paso (más pesos para actualizar).
 
![RMS](https://raw.githubusercontent.com/faturita/nnet/master/images/autoencoder12.png)

En 1h y 6 m alcanza 18/32 de exito en recuperar los patrones originales.


# Refactoring

Reescribo el código aislando lo escencial para el MLP modo autoencoder.  Y le agrego

* Actualización por el batch entero
* Dropout
* Cambio la función de activación a softsign x/(1+|x|) [5].

# 35x10x2x10x35

Con la nueva implementación converge a todos los patrones sin errores.  Corta en 26.000.000 de iteraciones cuando el RMS baja de 0.01 (converjencia perfecta).

```
Success 32/32 rate:     1.0000
OKs: 1120, 1120
Seed: 1762810527
Tries: 26154688
Final RMS: 0.0100000864
Final Eta: 0.000010
1-Bit error success 32/32 rate:     1.0000
Elapsed time 6818 [s] (    113.63 [min])
``` 

<img width="624" height="467" alt="image" src="https://github.com/user-attachments/assets/a74d31f9-9a8d-4902-811a-f18d76517620" />


# Referencias

* [1] Plagianakos, "An Improved Backpropagation Method with Adaptive Learning Rate", 1998
* [2] LeCunn, Klaus Robert Muller, "Efficient BackProp", 1998
* [3] Gloriot, Bengio, "Understanding the difficulty of training deep feedforward neural networks", 2010
* [4] https://people.sc.fsu.edu/~jburkardt/cpp_src/praxis/praxis.html
* [5] Marcu, D. C., & Grava, C. (2021, June). The impact of activation functions on training and performance of a deep neural network. In 2021 16th International Conference on Engineering of Modern Electric Systems (EMES) (pp. 1-4). IEEE.
