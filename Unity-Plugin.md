# Primeiros passos:


## Integração a outro projeto
Para criar uma JAR, será necessário utilizar o Gradle (sistema de automatização de compilação) e o mesmo deve possuir o seguinte código:
```
task deleteJar(type: Delete){
    delete 'libs/blePlugin.jar'
}

task createJar(type: Copy) {
    from("build/intermediates/aar_main_jar/release/syncReleaseLibJars/") {
        include("classes.jar")
    }
    into("libs")
    rename("classes.jar", "UnityBLEPlugin.jar")
}


createJar.dependsOn(deleteJar, build)
```

Este código irá rodar a automação do gradle para produzir uma build no path: build/intermediates/aar_main_jar/release/ (caso a pasta "build" e  "libs" não exista, será necessário criar uma nova em PlayBlowBLE/PlayBlowPlugin).

Importar JARS necessárias
o BLEManager depende do UnityPlayer, pode ser encontrado no seguinte path:
2023.1.18f1\Editor\Data\PlaybackEngines\AndroidPlayer\Variations\mono\Development\Classes (local onde o seu unity foi instalado)

Após isso, você estará pronto para gerar o arquivo jar pela função "createJar" do gradle e poderá copiar a jar pronta da pasta "libs" que você criou previamente.

## Arquivo zip

Para o arquivo zip, você apenas irá atualizar onde o arquivo do UnityPlayer está localizado em seu computador e executar a função "createJar" do gradle.

# Unity BLE Bridge

Será o principal responsável do lado do java para a comunicação, ele é instanciado quando o JAR (do lado do unity) for instanciado, assim, é possível obter todos os métodos que estão dentro dele. (É necessário ter os métodos que podem ser chamados dentro dele, caso não exista, eles não são acessíveis na parte da Unity)

Do lado da Unity
Como instanciar ele do lado do Unity:
```
using UnityEngine.Android;

private AndroidJavaObject unityBLEBridge = null; //Unity cria um objeto java em c#, ocorre comunicação através do JNI

AndroidJavaClass pluginClass = new AndroidJavaClass("com.rafael.playblowplugin.UnityBLEBridge"); 
pluginClass.CallStatic("initialize");
unityBLEBridge = pluginClass.CallStatic<AndroidJavaObject>("getInstance");

unityBLEBridge.CallStatic("startScan"); //nome "startScan" é em referencia ao que possui do lado do java!

```
![image](https://github.com/RafaelSSchneider/BLE-Android-Library-for-Unity/assets/20550252/2dc42040-8d49-4ac7-ad30-e28410537dbd)

Modelo de como ocorre as comunicações entre as duas linguagens de programação.

# BLE Manager

Do lado da Unity:
É que irá inicializar o plugin dentro do Unity, ele irá chamar a classe na qual irá criar uma instancia do Plugin 

Do lado do Java:
Responsável por todas functions que são possíveis serem executadas do lado do Java, desde se conectar até ler os dados do aparelho, onde elas são criadas para o dispositivo que é utilizado
## ScanCallback

## BluetoothGattCallback

# Unity Object

Define o que terá de informações a serem enviadas para o Unity, como um JSON.




