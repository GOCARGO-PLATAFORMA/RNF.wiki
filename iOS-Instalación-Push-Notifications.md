# iOS Instalación

> Cabe recordar que para poder instalar y que funcionen tus pruebas debes tener una cuenta de [Developer Apple ](https://developer.apple.com/) Activa.

### 1. Configurar GoogleService-Info.plist  
Un _GoogleService-Info.plist_ es archivo que contiene toda la información que requiere Firebase iOS SDK para conectarse a su proyecto de Firebase. Para generar automáticamente el archivo plist, siga las instrucciones de la consola Firebase para "Agregar Firebase a su aplicación".  
> **Atención**  
> Solo bastara con colocar el pakete de su aplicación en la configuración de Firebase para generar el archivo **.plist**

Una vez descargado, agregue el archivo a su aplicación iOS usando 'Archivo> Agregar archivos a "[NOMBRE DE SU APLICACIÓN]" ...' en XCode.

### 2. Inicializar Firebase
Para iniciar el SDK nativo en su aplicación, agregue lo siguiente a su archivo ios/[YOUR APP NAME]/AppDelegate.m  

A) En la parte superior del archivo:  

 `#import <Firebase.h>`


B) Al comienzo del `didFinishLaunchingWithOptions:(NSDictionary *)launchOptionsmétodo` agregue la siguiente línea:  

 `[FIRApp configure];`

Se recomienda agregar la línea dentro del método ANTES de crear el RCTRootView . De lo contrario, la inicialización puede ocurrir después de que ya se requiera su código JavaScript, lo que lleva a **app not initialised** excepciones.

### 3. Instalando Firebase

Firebase recomienda utilizar **Cocoapods** para instalar el SDK de Firebase.  
Sigue las instrucciones para instalar Cocoapods y crea tu Podfile.

cd ios directory
`pod init`

Simplemente agregue lo siguiente a su `Podfile` nivel superior o dentro del objetivo principal del proyecto:   

`target 'PROYECTO' do`
   
`pod 'Firebase/Core' #<-- add this line`
`pod 'Firebase/Messaging', '~> 5.11.0'` #<-- add this line`

Luego solo ejecuta `pod install`

**Atención**  
Puede que te ocurra un error de este tipo: 

`Analyzing dependencies`  
`[!] The target 'PROYECTO-tvOSTests' is declared twice.`  

Este error se ocasiona cuando porque este **target** se encuentra repetido, comenta la segunda coincidencia que encuentres.

**Link React Native Firebase (Recomendado) Correr:**

`react-native link react-native-firebase`

### 4. Certificados de configuración
Siga las instrucciones en la [documentación de Firebase](https://firebase.google.com/docs/cloud-messaging/ios/certs) sobre cómo configurar sus certificados APN con FCM.  
-Cómo crear un ID de app y  
-Crea el perfil de aprovisionamiento.  
  
Luego de esto, en configuración del proyecto de Firebase>Mensajeria en la nube  
Debes subir la Clave de autenticación de APNs descargada.

### Habilitar las capacidades (capabilities)
En Xcode, habilita las siguientes capacidades:

1) Notificaciones Push 
2) Modos de fondo> Notificaciones remotas

## Finish
Por ultimo prueba en tu dispositivo con el comando: `react-native run-ios --device "iPhone de Edwin"`  porque
es probable que tu **emulador** no funcionen correctamente con las notificaciones.


## Continua con la implementación