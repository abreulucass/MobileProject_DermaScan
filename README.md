# DermaScan

Aplicativo Android que analisa a imagem de uma mancha na pele com visão computacional e explica o resultado com um modelo de linguagem.

> Projeto acadêmico (disciplina de desenvolvimento mobile — Sistemas de Informação, UFAM/ICET). **Não substitui avaliação médica.**

<!-- TODO: print ou GIF do fluxo (selecionar imagem → classificação → explicação) -->

## Como funciona

1. O usuário seleciona uma imagem da pele na galeria.
2. A imagem é enviada em base64 para um workflow do **Roboflow** (`detect-and-classify`), que retorna a classe prevista e a confiança.
3. O resultado vira um prompt para o **Gemini 2.0 Flash**, que devolve uma explicação, detalhes e dicas.
4. A tela de diagnóstico mostra a imagem, a classificação e a explicação.

## Stack

- Kotlin, Jetpack Compose, Material 3
- MVVM com `AndroidViewModel` + `StateFlow`
- Retrofit + Gson, Coroutines
- Coil (carregamento de imagem)
- APIs: Roboflow Inference (workflow), Google Gemini

## Estrutura

```text
app/src/main/java/br/com/abreulucas/mobileproject2/
├── features/
│   ├── apiRoboflow/   # modelo, serviço Retrofit e ViewModel da classificação
│   ├── apiGemini/     # modelo, serviço Retrofit e ViewModel da explicação
│   └── images/        # modelo da imagem enviada
├── view/              # DiagnosticoScreen (Compose)
└── common/            # tema e utilitários
```

## Como rodar

Requisitos: Android Studio (JDK 17+), Android SDK 35, `minSdk` 26.

As chaves de API ficam em `local.properties`, que não vai para o git:

```properties
GEMINI_API_KEY=sua_chave_do_google_ai_studio
ROBOFLOW_API_KEY=sua_chave_do_roboflow
```

Depois é só abrir o projeto no Android Studio e rodar o módulo `app`. Pela linha de comando: `./gradlew installDebug`.
