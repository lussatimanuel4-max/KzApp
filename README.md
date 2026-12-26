# KzApp: Gestão Financeira Offline

**O teu dinheiro, as tuas regras. Sem internet.**

Aplicação mobile de gestão financeira pessoal, desenhada para estudantes angolanos. Funciona 100% offline: os dados ficam apenas no telemóvel do utilizador, sem servidores, sem contas e sem anúncios.

## Índice

- [Sobre](#sobre)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Como correr localmente](#como-correr-localmente)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Roadmap](#roadmap)
- [Contribuições](#contribuições)
- [Autor](#autor)
- [Licença](#licença)

## Sobre

Muitos estudantes não sabem para onde vai o seu dinheiro, e as apps de finanças existentes exigem ligação constante à internet, o que é um problema em Angola. Além disso, dados financeiros são sensíveis e não deviam ser partilhados com terceiros.

O KzApp resolve isto como um livro de contas digital: registo rápido de ganhos e gastos, análises visuais e metas de poupança, tudo guardado localmente, com design em Dark Mode e tipografia Inter.

## Funcionalidades

| Funcionalidade | Descrição |
| --- | --- |
| 100% offline | Perfil, transações e metas guardados no dispositivo com AsyncStorage |
| Registo de transações | Entradas (Recebi) e saídas (Gastei) com categorias visuais |
| Histórico inteligente | Agrupamento por dia, filtros por tipo e por mês |
| Análises gráficas | Top 5 dias com mais gastos e gastos por categoria |
| Metas financeiras | Objetivos de poupança com acompanhamento de progresso |
| Relatórios em PDF | Resumo mensal das transações, partilhável |
| Atualizações | Notificação de novas versões via GitHub Pages |
| Doações | Apoio ao projeto via Unitel Money |
| Dark Mode nativo | Preto puro e tons de cinza elevados |

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Framework | React Native com Expo SDK 57 |
| Linguagem | JavaScript (ES6+) |
| Navegação | React Navigation v7, Bottom Tabs e Native Stack |
| Armazenamento | `@react-native-async-storage/async-storage` |
| Gráficos | `react-native-gifted-charts` e `react-native-svg` |
| Documentos | `expo-print`, `expo-sharing` e `expo-file-system` |
| Build | EAS Build, APK universal |

## Como correr localmente

### Pré-requisitos

- Node.js 20 ou superior
- App Expo Go no telemóvel, Android ou iOS, ou um emulador

### Passos

```bash
# 1. Clonar o repositório
git clone https://github.com/lussatimanuel4-max/KzApp.git

# 2. Entrar na pasta
cd KzApp

# 3. Instalar as dependências
npm install

# 4. Iniciar o Expo
npx expo start
```

Depois lê o QR Code com o Expo Go. No terminal, prime `a` para abrir no emulador Android ou `i` para o simulador iOS.

## Estrutura do projeto

```text
src/
├── components/   Componentes reutilizáveis
├── context/      ThemeContext e cores do Dark Mode
├── screens/      Ecrãs: Home, Histórico, Análises, Metas, Perfil
├── storage/      Lógica de AsyncStorage
├── theme/        Paleta de cores e tipografia
└── utils/        Cálculos, formatação, categorias e PDF
```

## Roadmap

- [x] Versão Android
- [ ] Versão iOS
- [ ] Screenshots e página de descarga

## Contribuições

Contribuições são bem-vindas. Para propor uma alteração:

1. Faz fork do repositório
2. Cria uma branch: `git checkout -b feat/a-tua-funcionalidade`
3. Faz commit das alterações
4. Abre um Pull Request a explicar o que mudou e porquê

Encontraste um bug ou tens uma ideia? Abre uma Issue.

## Autor

**Manuel Lussaty**, Angola
GitHub: [@lussatimanuel4-max](https://github.com/lussatimanuel4-max)

## Licença

MIT. Consulta o ficheiro [LICENSE](./LICENSE) para mais detalhes.

<p align="center">Em contínuo desenvolvimento</p>