# Ejercicio 1

## Errores detectados

1. network dentro del servicio no coincide con el network al que ira conectado.
2. No hace falta añadir version ya que esta obsoleto
3. No existe la version 22 en el hub de docker, tiene que poner 22.04

## Cambios realizados

1. Añadido el comando sleep infinity para que no se duerma el proceso
2. Eliminado la version ya que en las ultimas actualizaciones no es necesaria
3. Arreglado el error de sintaxis en networks
