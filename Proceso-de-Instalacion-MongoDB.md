
# 🛠️ Proceso de instalación en Windows  
## MongoDB Community Edition

> ### 🔎 A tener en cuenta:  
> MongoDB Atlas es una opción de servicio MongoDB alojada en la nube que no requiere instalación local y ofrece un nivel gratuito para comenzar.  
> Desde la versión 6.0 de MongoDB en adelante:  
> - El **shell `mongo.exe` ya no está incluido**.  
> - Se usa ahora el nuevo shell oficial llamado **`mongosh`** (Mongo Shell), que se instala por separado.  
> - Las herramientas como `mongoimport`, `mongodump`, `mongostat`, etc., tampoco se incluyen por defecto.  

---

## 🧭 Paso 1: Ingresar a la página oficial

Debemos ir a la página oficial de MongoDB. En la parte superior, hacemos clic en **Productos** o **Products** y elegimos **Community Edition**.

🔗 [MongoDB Community Edition](https://www.mongodb.com/es/products/self-managed/community-edition)

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/MongoCommunity.png?raw=true" alt="Ir a la Community Edition" width="800">

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/PaginaPrincipal.png?raw=true" alt="Descargar Edicion Community" width="800">

---

## 📥 Paso 2: Descargar MongoDB

Una vez en la página de Community Edition, elegimos:
- El sistema operativo: **Windows**
- La versión recomendada: **7.0 o superior**
- El tipo de paquete:  
  - **MSI**: Instalador automático con asistente
  - **ZIP**: Solo extraer (más manual, pero flexible)

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/DescargarMSI.png?raw=true" alt="ZIP" height="300">

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/DescargarZip.png?raw=true" alt="MSI" height="300">

---

## ⚙️ Paso 3: Instalación

### Opción 1: Usando MSI (instalación automática)

Desde la terminal (CMD), navega a donde descargaste el `.msi` y ejecuta:

```console
msiexec.exe /l*v mdbinstall.log  /qb /i mongodb-windows-x86_64-7.0-signed.msi
```

Instala en `C:\Program Files\MongoDB\Server\7.0\bin` por defecto.

Opcionalmente puedes personalizar la instalación:

- Cambiar ubicación:

```console
msiexec.exe /l*v mdbinstall.log /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
  INSTALLLOCATION="C:\MongoDB\Server\7.0\"
```

- Omitir Compass:

```console
msiexec.exe /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
  SHOULD_INSTALL_COMPASS="0"
```

- Instalar componentes específicos:

```console
msiexec.exe /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
  ADDLOCAL="ServerService" ^
  SHOULD_INSTALL_COMPASS="0"
```

### Opción 2: Usando ZIP (instalación manual)

1. Haz clic derecho sobre el archivo `.zip` y elige **Extract All**.
2. Extrae en una carpeta como: `C:\MongoDB`

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/ExtracMongoDB.png?raw=true" alt="Extraer MongoDB" width="500">

3. (Opcional) Crea un archivo `mongod.cfg` en `C:\MongoDB\bin\` si deseas configurar rutas personalizadas.  
   Referencia oficial: [Opciones de configuración](https://www.mongodb.com/docs/v7.0/reference/configuration-options/#std-label-conf-file)

---

## 🗃️ Paso 4: Crear carpeta para base de datos

> Debes tener en cuenta que debes abrir tu cmd como administrador
> Presionas la tecla Windows y buscas cmd y entre las opciones que se despliegan debe salir algo como **Run as Administrator** o **Ejecutar como Administrador**
En caso de que no te salga esto, puedes dar click derecho sobre la aplicacion y elegir la opcion de **Ejecutar como Administrador**

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/EjecutarCMDAdmin.png?raw=true" alt="Ejecutar CMD como Administrador" width="500">

Desde la terminal:

```console
md C:\data\db
```

> Esa es la ruta por defecto donde MongoDB guardará los datos. Puedes cambiarla con `--dbpath`.

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/CrearDirectorioData.png?raw=true" alt="Crear el directorio Data" width="400">

---

## 🚀 Paso 5: Iniciar el servidor

Ejecuta en la terminal:

```console
"C:\MongoDB\bin\mongod.exe" --dbpath="C:\data\db"
```

Esto levanta el servidor de MongoDB.

---

## ⚠️ Problemas comunes

### Error: `mongod.lock` file in use

```console
Unable to create/open the lock file...
```

> Solución:
1. Cierra todas las consolas que estén ejecutando Mongo.
2. Ve a `C:\data\db` y borra el archivo `mongod.lock`
3. Reinicia `mongod.exe`

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/mongoLock.png?raw=true" alt="MongoLock" width="600">

---

## ❌ ¿Dónde está mongo.exe?

Desde la versión 6.0, **`mongo.exe` ya no existe**. Si ves este error:

```console
'bin\mongo.exe' is not recognized...
```

Es completamente normal.

---

## ✅ Solución oficial: instalar `mongosh`

1. Ve a 👉 [Descargar mongosh](https://www.mongodb.com/try/download/shell)
2. Elige:
   - OS: Windows
   - Tipo: ZIP
3. Extrae en una carpeta como: `C:\MongoShell`
4. Para conectarte, ejecuta:

```console
C:\MongoShell\bin\mongosh.exe
```

Si `mongod` está corriendo, se conectará a `localhost:27017` automáticamente.

---

## 🔧 ¿Y las herramientas como `mongoimport`, `mongostat`, etc.?

1. Descárgalas desde:  
👉 [MongoDB Database Tools](https://www.mongodb.com/try/download/database-tools)

2. Extrae en: `C:\MongoTools`
3. Desde consola puedes usarlas así:

```console
C:\MongoTools\bin\mongostat.exe
```

⚠️ Si ves este error:

```console
failed to connect to mongodb://localhost/...
```

Asegúrate de que `mongod.exe` esté ejecutándose antes de usar herramientas.

---

## 🧠 BONUS: GUI alternativa — MongoDB Compass

Si quieres una interfaz gráfica amigable:

- Ya viene con el instalador `.msi` si no lo desactivaste.
- O puedes descargarlo por separado desde:  
👉 [MongoDB Compass](https://www.mongodb.com/products/compass)

---

## ✅ Verificación final

Si hiciste todo bien, deberías tener:

- Un servidor Mongo corriendo (`mongod`)
- Una shell funcionando (`mongosh`)
- Herramientas disponibles (`mongoimport`, `mongostat`, etc.)
- Opcional: MongoDB Compass instalado

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/CarpetasMongoDBShellTools.png?raw=true" alt="Carpetas extraidas finales" width="1000">

<img src="https://github.com/PlataformasWeb-P-AA2025/consulta-01-nahomi2004/blob/main/imagenes/MongoFunciona.png?raw=true" alt="Mongo Iniciado correctamente" width="800">

# 📚 Bibliografía:
Team, M. D. (s. f.). Install MongoDB Community Edition on Windows. Database Manual v7.0 - MongoDB Docs. 
      https://www.mongodb.com/docs/v7.0/tutorial/install-mongodb-on-windows/

Team, M. D. (s. f.-b). Install mongosh. Mongosh - MongoDB Docs. https://www.mongodb.com/docs/mongodb-shell/install/

Xelu. (s. f.). cmd. Microsoft Learn. https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/cmd

Team, M. D. (s. f.-c). The MongoDB Database Tools documentation. Database Tools - MongoDB Docs. https://www.mongodb.com/docs/database-tools/