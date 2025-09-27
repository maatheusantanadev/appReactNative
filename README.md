# appReactNative

  ## APP React Native com Expo usando WebView e StyleSheet para estilização.



 1️⃣ Criar o projeto
 ```
npx create-expo-app nomedaempresa
cd nomedaempresa
```

 2️⃣ Instalar o WebView
 ```
npx expo install react-native-webview
```

3️⃣ Implementar o WebView
```
Edite o App.js:
```
```

import React from 'react';
import { SafeAreaView, StyleSheet, StatusBar } from 'react-native';
import { WebView } from 'react-native-webview';

export default function App() {
  return (
    <SafeAreaView style={styles.container}>
      <WebView 
        source={{ uri: 'https://ENDEREÇO_DO_SITE_DA_EMPRESA' }} 
        style={styles.webview}
      />
      <StatusBar style="auto" />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
  webview: {
    flex: 1,
  },
});
```
 4️⃣ Configurar Splash Screen e Ícone
 ```
Crie um ícone (1024x1024px).

Crie uma splash screen com a identidade visual da empresa.

Coloque em /assets e configure no app.json:
```
```

{
  "expo": {
    "name": "nomedaempresa",
    "slug": "nomedaempresa",
    "icon": "./assets/icon.png",
    "splash": {
      "image": "./assets/splash.png",
      "resizeMode": "contain",
      "backgroundColor": "#ffffff"
    },
    ...
  }
}
```
```
Obs. "backgroundColor" o recomendável é que seja a cor da página do seu cliente.
```


5️⃣ Testar o app
```
npx expo start
Abra com o Expo Go no celular.
```



6️⃣ Gerar o APK para Android
```
npx expo build:android


ou com EAS Build (recomendado):

npx expo install eas-cli
npx eas build -p android --profile production



📦 APK tradicional (expo build:android):
Gera um APK (Android Package) direto.
É um arquivo instalável que você pode enviar para a Play Store ou instalar manualmente (sideload).
O expo build:android usa a infraestrutura Classic Build, mais limitada e com menos opções de configuração.
Está sendo descontinuado: o Expo recomenda usar o EAS Build para projetos novos.

🚀 EAS Build (eas build)
EAS (Expo Application Services) é o sistema moderno do Expo.
Permite gerar APK ou AAB (Android App Bundle).
O AAB é o formato exigido pelo Google Play hoje (ele gera APKs otimizados para cada aparelho).
O EAS Build é mais flexível, suporta:
Builds com configuração nativa (eject),
Plugins nativos,
Builds para iOS sem eject,
Várias configurações de build (development, preview, production).
```

7️⃣ Publicar na Play Store
```
Criar uma conta na Google Play Console.
Pagar a taxa única de US$ 25.
Criar o app, enviar o APK/AAB, configurar título, descrição, imagens.
Publicar e aguardar a aprovação do Google.

💰 Monetizar
Cobrar de R$ 500 a R$ 2.000 por projeto simples assim, dependendo do cliente.
```

✅ Resumo
```
Simples: app carrega o site via WebView.
Estilização: StyleSheet básico do React Native.
Marca: ícone e splash screen personalizados.
Entrega: APK pronto para Play Store.
```