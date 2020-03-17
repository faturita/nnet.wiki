# Clustering

Los pesos sinápticos se inicializan al azar entre -1 y 1.

![Pesos](https://raw.githubusercontent.com/faturita/nnet/master/images/kohonen0.png)

La entrada corresponde a patrones que están claramente estructurados en tres clusters.

![Entrada](https://raw.githubusercontent.com/faturita/nnet/master/images/kohonen1.png)

Luego del entrenamiento, los pesos buscan mapear el espacio representado por las entradas de la manera más regular posible.

![Pesos](https://raw.githubusercontent.com/faturita/nnet/master/images/kohonen2.png)

# TSP Solving
La red de Kohonen se puede utilizar también para resolver el TSP.

Los pesos originalmente están orientados en un círculo.  Las entradas son las ciudades.

![Inicial](https://raw.githubusercontent.com/faturita/nnet/master/images/kohonen3.png)

Luego, mediante una regla de actualización que sólo altera los vecinos en base al índice del array:

```
            if ((s != winner) && ( (abs (s - winner) <= 10)
                || (abs (s + winner - Di[1]) <= 10) ) )
```

y la actualización de los pesos de los vecinos es:

```
                   *(W[0] + s * Di[0] + i) +=
                        (
                         (1.0 / (100.0 * abs(s - winner))) *
                         (E[0][i] - *(W[0] + s * Di[0] + i))
                        );
```

![Inicial](https://raw.githubusercontent.com/faturita/nnet/master/images/kohonen4.png)

# Más info:
* https://diego.codes/post/som-tsp/ 

