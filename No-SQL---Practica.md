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
