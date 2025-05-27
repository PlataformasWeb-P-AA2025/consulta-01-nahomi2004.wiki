> Aclarar que el proceso de instalacion la hare en el sistema operativo de Windows.

# Proceso de instalación en Windows
## MongoDB Community Edition

> A tener en cuenta: 
> MongoDB Atlas es una opción de servicio MongoDB alojada en la nube que no requiere gastos generales de instalación y ofrece un nivel gratuito para comenzar.
> El shell MongoDB (Mongosh) no está instalado con el servidor MongoDB. Debe seguir las instrucciones de instalación de Mongosh para descargar e instalar Mongosh por separado.

### Paso 1: Ingresar página Web
Primero debemos ir a la página oficial de MongoDB, en la parte superior hacemos click en **Productos** o **Products** y elegimos **Community Edition** o **Edición comunitaria**.

> Link hacia [MongoDB Community Edition](https://www.mongodb.com/es/products/self-managed/community-edition)

### Paso 3: Descarga del archivo

Una vez se haya dirigido a MongoDB Community Edition, debe dar click en el botón de Descargar que le sale en la pantalla.
Luego debe dirigirse a la parte inferior de la pagina y podra visualizar la versión a istalar, el sistema operativo en que va a instalar y la extencion del archivo a descargar.
Usted dependiendo de sus necesidades puede escoger la version a instalar. En Windows es recomendable instalar la última versión estable, o la versión 7.0 o superior.
El tipo de archivo depende de la necesidad y a lo que este adaptado. Existen dos tipos de extención de archivos que puede descargar:
1. MSI
2. ZIP

### Paso 4: Ejecución del archivo descargado
#### 1. MSI
Desde el cmd o terminal, vaya al directorio que contiene el archivo de instalación .msi y ejecute:

```
msiexec.exe /l*v mdbinstall.log  /qb /i mongodb-windows-x86_64-7.0-signed.msi
```

Debe tener en cuenta que MongoDB se instalara en el directorio predeterminado `C: \ Archivos de programa \ MongoDB \ Server \ 7.0 \ bin`.
Para especificar una ubicación de instalación diferente para los ejecutables, agregue el valor InstallLocation. 

```
msiexec.exe /l*v mdbinstall.log  /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
            INSTALLLOCATION="C:\MongoDB\Server\7.0\"
```

Otro detalle a tener en cuenta es que se va a instalar automaticamente MongoDB Compass, en caso de que desee suprimir su instalación debe incluir explícitamente el argumento deber_install_compass = "0".

```
msiexec.exe /l*v mdbinstall.log  /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
            SHOULD_INSTALL_COMPASS="0"
```

En caso contrario, si se desea descargar componentes específicos, puede especificarlos con el argumento AddLocal utilizando una lista separada por comas que incluye uno o más de los siguientes conjuntos de componentes:

Component Set Name | Binaries Included in the Component Set
-- | --
ServerNoService | mongod.exe
ServerService | Set up mongod.exe as a Windows service.
Router | mongos.exe
MiscellaneousTools | mongodecrypt.exe, mongokerberos.exe, mongoldap.exe

Teniendo eso en cuenta, si quisiera descargar solo el componente mongos.exe lo haria de la siguiente forma:

```
msiexec.exe /l*v mdbinstall.log  /qb /i mongodb-windows-x86_64-7.0-signed.msi ^
            ADDLOCAL="ServerService" ^
            SHOULD_INSTALL_COMPASS="0"
```

LISTO! Has instalado correctamente MongoDB, o eso espero.

#### 2. ZIP
Esta instalación es mas facil, solo debes dirigirte a la carpeta donde hayas descargado el archivo hacer click derecho sobre él. Y escoges **Extract All** o **Extraer todo** y eliges la ruta mas cómoda para ti. Se recomienda `C:\MongoDB`

De forma **opcional** puede crear un arhivo de configuración para especificar opciones para MongoDB. Para hacerlo, cree un archivo llamado `MongoD.cfg` en el directorio `\bin\` dentro del directorio donde extrajo los archivos MongoDB (`<Directorio de instalación>\bin\mongod.cfg`). Para obtener más información sobre la creación de un archivo de configuración, consulte el [Archivo de Configuración](https://www.mongodb.com/docs/v7.0/reference/configuration-options/#std-label-conf-file). 

En este archivo puedes configurar donde se van a guardar los datos de forma predeterminada. Por defecto se usa la siguiente ruta `C:\Data\db`, pero si desea cambiarlo puede espeficiarlo en el archivo de configuración.

### Paso 4: Crear tu primera BD

> Debes tener en cuenta que debes abrir tu cmd como administrador
> Presionas la tecla Windows y buscas cmd y entre las opciones que se despliegan debe salir algo como **Run as Administrator** o **Ejecutar como Administrador**
En caso de que no te salga esto, puedes dar click derecho sobre la aplicacion y elegir la opcion de **Ejecutar como Administrador**

Ahora si, una vez en su cmd como Administrador, debe ejecutar lo siguiente:
```
cd C:\
md "\data\db"
```
