El problema es el que está presentado en [1] y se denomina "Font Learning Problem": tengo la codificación de las 26 letras del alfabeto más algunos símbolos adicionales, con lo que armo 32 patrones.  Cada uno corresponde a una matriz de 5x7, binaria, representando cada simbolo.

La idea es construir un DEEP Autoencoder que lo comprima.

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

# 35x35x35

Primero arranco con una capa oculta de 35.  Puedo representar con eso todos los patrones ?


![../dum/autoencoder1.png](Imagen)


