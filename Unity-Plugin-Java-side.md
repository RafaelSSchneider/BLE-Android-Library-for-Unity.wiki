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



# Unity Object



# BLE Manager


