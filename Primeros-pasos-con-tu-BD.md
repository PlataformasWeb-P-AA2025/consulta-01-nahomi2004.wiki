# Recordar como levantar tu servidor MongDB y ejecutar el mongosh.exe

1. 🧠 Levantar el servidor de MongoDB (desde el cmd como administrador)
```console
"C:\MongoDB\bin\mongod.exe" --dbpath="C:\data\db"
```

2. 🧠 Abrir una nueva terminal normal (no admin) y ejecutar
```console
"C:\MongoDB\bin\mongosh.exe"
```

3. 🧠 Crear la base de datos (opcional en realidad)
En MongoDB no se necesita crear explícitamente la base de datos antes de usarla. Se crea automáticamente cuando insertas datos. Pero si quieres prepararla desde la consola para verificar, puedes hacer:
```console
use nombre-de-la-bd
```
Esto cambia el contexto de la base de datos. Si aún no existe, Mongo la creará cuando inserte el primer documento.
Puede comprobar que está en la base correcta con:
```console
db
```
Y ver las bases de datos existentes con:
```console
show dbs
```

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/primerosPasosBD.png?raw=true" alt="Ir a la Community Edition" width="800">

# Insertar datos en MongoBD
Una vez que el servidor (mongod) esté corriendo y tener abierta la terminal con mongosh, ya puede ir a su script de Python (o cualquier otro lenguaje) y ejecutarlo.
Mongo se encargará de:
* Crear la base de datos (si no existe).
* Crear la colección (si no existe).
* Insertar todos los datos.