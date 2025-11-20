# Conversor de Moedas - AppCotação

Aplicativo Android desenvolvido em Kotlin e Jetpack Compose que realiza conversões de moedas em tempo real utilizando a API Frankfurter.

## 📱 Funcionalidades

*   **Listagem de Moedas**: Consulta dinâmica das moedas disponíveis via API.
*   **Conversão em Tempo Real**: Cálculo de taxas de câmbio atualizadas.
*   **Interface Moderna**: UI construída 100% com Jetpack Compose seguindo as diretrizes do Material Design 3.
*   **Tratamento de Erros**: Feedback visual para falhas de conexão ou erros na API.

## 🛠️ Arquitetura e Tecnologias

O projeto segue a **Arquitetura Recomendada para Apps Android** (MVVM + Repository Pattern) para garantir separação de responsabilidades e testabilidade.

*   **Linguagem**: Kotlin
*   **UI Toolkit**: Jetpack Compose
*   **Networking**: Retrofit 2 + Gson
*   **Gerenciamento de Estado**: ViewModel + StateFlow
*   **Assincronicidade**: Kotlin Coroutines
*   **Injeção de Dependência**: Manual (Factory Pattern)

### Estrutura de Pacotes

```
com.appcotacao
├── data
│   ├── model        # Data Classes (Response da API)
│   ├── remote       # Interface Retrofit e Cliente HTTP
│   └── repository   # Repositório (Fonte única de dados)
├── ui
│   ├── theme        # Temas e Cores (Compose)
│   ├── viewmodel    # Gerenciamento de estado da UI
│   └── CurrencyScreen.kt # Telas e Componentes UI
└── MainActivity.kt  # Ponto de entrada
```

## 📸 Capturas de Tela

*(Adicione aqui as capturas de tela do seu aplicativo rodando)*

## 🔗 Referências

*   [Guia de Arquitetura de Apps Android](https://developer.android.com/topic/architecture?hl=pt-br)
*   [Documentação da API Frankfurter](https://www.frankfurter.app/docs/)
*   [Jetpack Compose](https://developer.android.com/jetpack/compose)
*   [Retrofit](https://square.github.io/retrofit/)

## 🚀 Como Executar

1.  Clone este repositório.
2.  Abra o projeto no **Android Studio**.
3.  Aguarde a sincronização do Gradle.
4.  Execute em um emulador ou dispositivo físico com acesso à internet.
