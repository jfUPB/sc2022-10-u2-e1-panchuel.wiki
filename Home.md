# Argumentacion
Lo primero que se hizo en la funcion `getArray` fue obtener el tamaño del arreglo con la funcion `fgets`. Posteriormente dentro de un ciclo for se agregan los elementos del tamaño del arreglo obtenido anteriormente.Se utilizo el `malloc` para asignar el valor en cada espacio del array, y finalmente se cambian por los que se agregaron con otro `fgets` con `sscanf`.

Ya para la funcion `arrayCommon` hace un ciclo anidado donde cada espacio de `arrIn1` se compara con cada espacio del `arrIn2` y si son similares el tercer `for` lo que hace es guardar unicamente el de dato del `arrIn1` en la posicion actual del `arrOut` y finfalmente pasa a la siguiente `posicion`
