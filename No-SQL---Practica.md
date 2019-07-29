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

[Robot3T - NoSQL Gestor alterno](https://download-test.robomongo.org/windows/robo3t-1.3.1-windows-x86_64-7419c406.zip)

### 3. Crear conexión a MongoDB
1. Se crea conexión
2. Se usa la opcion **FROM URI**
![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P1.png)
3. Se adiciona la siguiente URI

***
mongodb+srv://<usuario>:<contraseña>@clasesjulian-zth9r.mongodb.net/test
clases/Colombia2018


mongodb+srv://<username>:<password>@clasesjulian-zth9r.mongodb.net/test


***

![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P2.png)


### 4. Realizar consulta en MongoDB
1. Se selecciona Restaurantes 
2. Se Selecciona OpenIntelligent shell

![](https://raw.githubusercontent.com/masdatascience/NOSql/master/3T-P4.png)



## Paso 2: Juguemos con MongoDB 

### Ejemplos adicionales
#### **Seleccionar datos**
<br> **seleccionar todo :** db.Analisis_familiar.find( {} )
<br> **filtrar por genero :** db.Analisis_familiar.find( { gender: ‘female’ } )
<br> **utilizar IN :** db.Analisis_familiar.find( {    family: { $in: [ 3, 5 ] } }
<br> **seleccionar campos especificos:** db.Analisis_familiar.find( {{gender: "female" }, {family: 1, father: 1, mother:1 }
                                      1:incluye campo , 0 excluye campo
<br> **Condicional AND:** db.Analisis_familiar.find( {      gender: ‘female’, family: { $lt: 5}  } )
<br> **Condicional OR:** db.Analisis_familiar.find( { gender: ‘female’, family: { $lt: 5}  } )
<br> **LIKE:** db.Analisis_familiar.find( {} ).sort({gender:1})  Si es desc es valor es -1
<br> **Contar:** db.Analisis_familiar.count()
<br> **DISTINCT:**db.Analisis_familiar. distinct(gender)
<br> **ANIDADAS 1:** db.Restaurantes.find( { "address.building": "1007"   } )
<br> **ANIDADAS 2:** db. Restaurantes.find({ "address.coord.0": { $lt: -73} )
<br> ** Valores :** lt es < , $lte es <= , gt > , gte >= , neq es <>
<br> **Crear collections :** db.createCollection("estudiantes")
<br> db.estudiantes.insertOne( {
     id_est: 1234,
     nombre: “Julian”,
     edad: 98 } )


El objetivo es aplicar las sentencias de MongoDB para resolver los siguientes ejercicios
<br> **1.** Escriba una consulta para mostrar todos los documentos de la colección 
<br> **2.** Escriba una consulta para mostrar los campos restaurant_id, name, borough y cuisine 
<br> **3.** Escriba una consulta para mostrar los campos restaurant_id, name, borough and cuisine, pero excluya el campo_id 
<br> **4.** Escriba una consulta para mostrar los campos restaurant_id, name, borough y zip code, pero excluya el campo id  
<br> **5.** Escriba una consulta para mostrar todos los restaurantes que se encuentra en el barrio Bronx 
<br> **6.** Escriba una consulta para mostrar los primeros 10 restaurantes que se encuentran en el distrito Bronx.  
<br> **7.** Escriba una consulta para mostrar los siguientes 10 restaurantes después de omitir los primeros 10 que se encuentran en el barrio Bronx   
<br> **8.** Escribe una consulta para encontrar los restaurantes que obtuvieron una puntuación de más de 95
<br> **9.** Escribe una consulta para encontrar los restaurantes que obtuvieron una puntuación, más de 74 pero menos de 100. 
<br> **10.** Escriba una consulta para encontrar los restaurantes que se encuentran en el valor de latitud menor que -93.123168.
<br> **11.** Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de "estadounidense" y su puntaje de calificación más de 60 y una latitud menor que -60.123168. Ir al editor 
<br> **12.** Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de 'estadounidense' y obtuvo una puntuación de más de 74y ubicada en la longitud menor de -60.123168.  (No use el operador $and)
<br> **13.** Escriba una consulta para encontrar los restaurantes que no preparan ninguna cocina de "estadounidense" y logre un punto de calificación "A" que no pertenece a la ciudad de Brooklyn. El documento debe mostrarse de acuerdo con la cocina en orden descendente.  
<br> **14.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que contienen 'Wil' como las tres primeras letras de su nombre. 
<br> **15.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que contienen 'ces' como las tres últimas letras de su nombre. 
<br> **16.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que contienen 'Reg' como tres letras en algún lugar de su nombre.
<br> **17.** Escriba una consulta para encontrar los restaurantes que pertenecen al Bronx  y preparara platos estadounidenses o chinos.
<br> **18.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que pertenecen al condado de Staten Island o Queens o Bronxor Brooklyn. 
<br> **19.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que NO pertenecen al condado de Staten Island o Queens o Bronxor Brooklyn.
<br> **20.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina para los restaurantes que obtuvieron una calificación que no supera el 10. 
<br> **21.** Escriba una consulta para encontrar el ID del restaurante, el nombre, el distrito y la cocina de los restaurantes que prepararon un plato, excepto "Americano" y "Chinees" o el nombre del restaurante comienza con la letra "Wil".  
<br> **22.** Escriba una consulta para encontrar el ID del restaurante, el nombre y las calificaciones de los restaurantes que obtuvieron una calificación de "A" y obtuvieron 11 puntos en la fecha  "2014-08-01"
<br> **23.** Escriba una consulta para encontrar el ID del restaurante, el nombre y las calificaciones de los restaurantes en los que el segundo elemento de la matriz de calificaciones contiene una calificación de "A" y una puntuación de 9 en una fecha  "2014-08-11Z"
<br> **24.** Escriba una consulta para encontrar el Id. Del restaurante, el nombre, la dirección y la ubicación geográfica de los restaurantes donde el segundo elemento de la matriz de coordenadas contiene un valor que es más de 42 y hasta 52. 
<br> **25.** Escriba una consulta para organizar el nombre de los restaurantes en orden ascendente junto con todas las columnas. 
<br> **26.** Escribe una consulta para organizar el nombre de los restaurantes en forma descendente junto con todas las columnas. 
<br> **27.** Escriba una consulta para organizar el nombre de la cocina en orden ascendente y para esa misma cocina, debe estar en orden descendente. 
<br> **28.** Escribe una consulta para saber si todas las direcciones contienen la calle o no. 
<br> **29.** Escriba una consulta que seleccionará todos los documentos en la colección de restaurantes donde el valor del campo coord es Doble. 
<br> **30.** Escriba una consulta que seleccionará el Id., El nombre y las calificaciones de los restaurantes para los restaurantes que devuelven 0 como resto después de dividir la puntuación por 7. 
<br> **31.** Escriba una consulta para encontrar el nombre, el municipio, la longitud, la actitud y la cocina del restaurante para esos restaurantes que contengan 'mon' como tres letras en algún lugar de su nombre. 
<br> **32.** Escriba una consulta de MongoDB para encontrar el nombre del restaurante, el municipio, la longitud y la latitud y la cocina para los restaurantes que contienen 'Mad' como las tres primeras letras de su nombre. 
 