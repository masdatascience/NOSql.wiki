# NOSQL - USANDO MONGODB COMO NUESTRA BASE DE DATOS

El objetivo es aplicar los conocimientos de consultas en la base de datos descrita.

## Paso 1: Acceder a MongoDB on cloud 

### 1. Abrir software 3T Studio
### 2. Reconocimiento del entorno

1. Conexiones existentes
2. Zona de trabajo, básicamente donde se escriben los scripts
3. Resultado de los scripts
4. Menú y opciones de la herramienta 

![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-Ambiente.png)

### 3. Crear conexión a MongoDB
1. Se crea conexión
2. Se usa la opcion **FROM URI**
![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P1.png)
3. Se adiciona la siguiente URI

***
mongodb://clases:password@clasesjulian-shard-00-00-zth9r.mongodb.net:27017,clasesjulian-shard-00-01-zth9r.mongodb.net:27017,clasesjulian-shard-00-02-zth9r.mongodb.net:27017/test?ssl=true&replicaSet=clasesJulian-shard-0&authSource=admin&retryWrites=true

***

![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P2.png)


### 4. Realizar consulta en MongoDB
1. Se selecciona Restaurantes 
2. Se Selecciona OpenIntelligent shell

![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P4.png)



## Paso 2: Juguemos con MongoDB 

El objetivo es aplicar las sentencias de MongoDB para resolver los siguientes ejercicios
1. Escriba una consulta para mostrar todos los documentos de la colección 
2. Escriba una consulta para mostrar los campos restaurant_id, name, borough y cuisine 
3. Escriba una consulta para mostrar los campos restaurant_id, name, borough and cuisine, pero excluya el campo _id 
4. Escriba una consulta para mostrar los campos restaurant_id, name, borough y zip code, pero excluya el campo _id  
5. Escriba una consulta para mostrar todos los restaurantes que se encuentra en el barrio Bronx 
6. Escriba una consulta para mostrar los primeros 10 restaurantes que se encuentran en el distrito Bronx.  
7. Escriba una consulta para mostrar los siguientes 10 restaurantes después de omitir los primeros 10 que se encuentran en el barrio Bronx   
8. Escribe una consulta para encontrar los restaurantes que obtuvieron una puntuación de más de 90
9. Escribe una consulta para encontrar los restaurantes que obtuvieron una puntuación, más de 80 pero menos de 100. 

10. Escriba una consulta para encontrar los restaurantes que se encuentran en el valor de latitud menor que -95.754168.
11. Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de "estadounidense" y su puntaje de calificación más de 70 y una latitud menor que -65.754168. Ir al editor 
12. Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de 'estadounidense' y obtuvo una puntuación de más de 70 y ubicada en la longitud menor de -65.754168.  (No use el operador $and)
13. Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de "estadounidense" y logre un punto de calificación "A" que no pertenece a la ciudad de Brooklyn. El documento debe mostrarse de acuerdo con la cocina en orden descendente.  
14. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que contienen 'Wil' como las tres primeras letras de su nombre. 
15. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que contienen 'ces' como las tres últimas letras de su nombre. 
16. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que contienen 'Reg' como tres letras en algún lugar de su nombre.
17. Escriba una consulta para encontrar los restaurantes que pertenecen al Bronx  y preparara platos estadounidenses o chinos.
18. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que pertenecen al condado de Staten Island o Queens o Bronxor Brooklyn. 
19. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que NO pertenecen al condado de Staten Island o Queens o Bronxor Brooklyn.
20. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que obtuvieron una calificación que no supera el 10. 
21. Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que prepararon un plato, excepto "Americano" y "Chinees" o el nombre del restaurante comienza con la letra "Wil". Ir al editor 
22. Escriba una consulta para encontrar el ID del restaurante, el nombre y las calificaciones de los restaurantes que obtuvieron una calificación de "A" y obtuvieron 11 puntos en la fecha  "2014-08-11"
23. Escriba una consulta para encontrar el ID del restaurante, el nombre y las calificaciones de los restaurantes en los que el segundo elemento de la matriz de calificaciones contiene una calificación de "A" y una puntuación de 9 en una fecha  "2014-08-11Z"
24. Escriba una consulta para encontrar el Id. Del restaurante, el nombre, la dirección y la ubicación geográfica de los restaurantes donde el segundo elemento de la matriz de coordenadas contiene un valor que es más de 42 y hasta 52. 
25. Escriba una consulta para organizar el nombre de los restaurantes en orden ascendente junto con todas las columnas. 
26. Escribe una consulta para organizar el nombre de los restaurantes en forma descendente junto con todas las columnas. 
27. Escriba una consulta para organizar el nombre de la cocina en orden ascendente y para esa misma cocina, debe estar en orden descendente. 
28. Escribe una consulta para saber si todas las direcciones contienen la calle o no. 
29. Escriba una consulta que seleccionará todos los documentos en la colección de restaurantes donde el valor del campo coord es Doble. 
30. Escriba una consulta que seleccionará el Id., El nombre y las calificaciones de los restaurantes para los restaurantes que devuelven 0 como resto después de dividir la puntuación por 7. 
31. Escriba una consulta para encontrar el nombre, el municipio, la longitud, la actitud y la cocina del restaurante para esos restaurantes que contengan 'mon' como tres letras en algún lugar de su nombre. 
32. Escriba una consulta de MongoDB para encontrar el nombre del restaurante, el municipio, la longitud y la latitud y la cocina para los restaurantes que contienen 'Mad' como las tres primeras letras de su nombre. Ir al editor
 