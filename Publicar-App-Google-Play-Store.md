## Nueva guia super completa para sumar al contenido de este wiki

http://tutorials.pluralsight.com/front-end-javascript/ionic-framework-a-definitive-10-000-word-guide#google-play-store

Se comenzo siguiendo la guia en :
http://ionicframework.com/docs/guide/publishing.html

### 1-  Build Release

Si se esta actualizando una aplicacion existente, ir a

```config.xml``` y aumentar el numero en ```version```por ejemplo de version ```0.0.2```a ```0.0.3```

luego 

Correr este comando: 
 ``` sudo cordova build --release android ```

Se genera el 'unsigned package'

```
Built the following apk(s):
    /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/build/outputs/apk/android-release-unsigned.apk

```
### 2- Firmar el paquete (saltar para actualizar un paquete)
_Solo generar el private key si se sube la primer vez, si se esta actualizando un paquete que ya existe, utilizar el key generado al crearlo en el paso siguiente_

Generar un private key:

``` 
keytool -genkey -v -keystore ebookme-key-store.keystore -alias ebookme -keyalg RSA -keysize 2048 -validity 10000 

```

Donde ```ebookme-key-store.keystore``` es el nombre del certificado que se generara en el directorio donde se corra ese comando.

Se llenan las respuestas del cuestionario y se setea el la clave del keyStore:120884

### 3.- Firmar el paquete con sudo:

```
sudo jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1 -keystore ebookme-key-store.keystore /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/build/outputs/apk/android-release-unsigned.apk ebookme
```

Enter Passphrase for keystore: 120884

### 4.- Crear version final

Se corre el siguiente comando para validar el paquete y generar un nuevo archivo con el nombre q se defina para subir al store:

```
sudo ~/Library/Android/sdk/build-tools/23.0.2/zipalign -v 4 /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/build/outputs/apk/android-release-unsigned.apk /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/build/outputs/apk/EbookMe.apk 

```

### 5- Google Play, registro y carga del paquete

- Al tener el paquete generado, ahora hay que ir a google play developer console y registrarse con un correo gmail, para eso cree este correo:

https://play.google.com/apps/publish/signup/
catwizard.dev@gmail.com

- Hacer click en ``Àdd new application```y seleccionar la opcion de subir un APK.

- Se elige la Alpha test, y se sube el APK generado en los pasos anteriores.

- Luego de subir el APK y crear la Alpha test, solo se puede llegar a publicar si completa toda la info en  STORE LINSTING.

Donde hay  un formulario q solicita  todos  los  product details, se debe tener:

    - titulo de la app
    - descripcion corta
    - descripcion larga (para esto se debe tener en cuenta la info en ete link: https://support.google.com/googleplay/android-developer/answer/113474)
   - screenshots : se requieren al menos dos
este link tiene info sobre lo que significan las imagenes que requieren aqui:
http://xayin.com/thisisatest.html

- Se define el raiting respondiendo otros cuestionarios  y finalmente se rellena toda la info de Pricing and Distribution


## Errores encontrados

-  Al correr este comando 
```   sudo cordova build --release android ```

dio error de :

```
[Error: Failed to find 'ANDROID_HOME' environment variable. Try setting setting it manually.
Failed to find 'android' command in your 'PATH'. Try update your 'PATH' to include path to valid SDK directory.]
```

Se installo el android sdk studio y se volvio a correr el comando

- lo que produjo otro error:

```
[Error: Please install Android target: "android-22".

Hint: Open the SDK manager by running: /Users/cindymarin/Library/Android/sdk/tools/android
You will require:
1. "SDK Platform" for android-22
2. "Android SDK Platform-tools (latest)
3. "Android SDK Build-tools" (latest)]
ERROR building one of the platforms: Error: /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/cordova/build: Command failed with exit code 2
You may not have the required environment or OS to build this project
Error: /Users/cindymarin/Proyectos/Bamboo/ebookme/src/main/ionic/ebookme/platforms/android/cordova/build: Command failed with exit code 2
```

Luego de seguir las instrucciones anteriores, solo tube que instalar el "SDK Platform" for android-22 en mi caso y volvi a correr el comando, lo que finalmente arrojo el unsigned package.

- Al intentar subir el  APK por primera vez, dio este error:

```
 You need to use a different package name because "com.ionicframework.starter" already exists in Google Play.

```

Esto se corrige modificando en el config.xml  el id del widget:

``` <widget id="io.catwizard.ebookme2"````


- Al intentar subir un nuevo APK , en la primera app que se habia creado, ebookme version 18 (0.0.1):

```
Upload failed
You need to use a different version code for your APK because you already have one with version code 18.
```

 Se soluciono cambiando en el config.xml el numero de version: version="0.0.1" a version="0.0.2"


- Al firmar el APK generado con otro certificado :

```
You uploaded an APK that is signed with a different certificate to your previous APKs. You must use the same certificate. Your existing APKs are signed with the certificate(s) with fingerprint(s):

```

Esto paso porque perdi el primer certificado con el que firme la app que fue publicada por primera vez en el store, entonces google play no permite subir nuevas versiones de esta app si no esta firmada con el mismo certificado.
Como perdi ese certificado me va a tocar subir una nueva app al store.

Se debe guardar el certificado muy bien de la app.

El certificado de la app Ebookme se encuentra en el dropbox/Bambu Soluciones/Ebookme