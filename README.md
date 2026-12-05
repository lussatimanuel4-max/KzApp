```markdown
# KzApp — Gestão Financeira Offline

<p align="center">
  <img src="./assets/icon.png" alt="KzApp Logo" width="120" />
</p>

<p align="center">
  <strong>O teu dinheiro, as tuas regras. Sem internet.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React%20Native-0.86.3-blue?style=flat-square&logo=react" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-57.0.33-black?style=flat-square&logo=expo" alt="Expo" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-yellow?style=flat-square&logo=javascript" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Android-API%2035-green?style=flat-square&logo=android" alt="Android" />
  <img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-purple?style=flat-square" alt="Licença MIT" />
</p>

---

## Sobre o Projeto

O **KzApp** (Kwanza App) é uma aplicação mobile de gestão financeira pessoal, desenhada especialmente para estudantes angolanos. O seu grande diferencial é ser **100% offline**, garantindo privacidade total e funcionamento mesmo em locais com internet instável.

O objetivo é simples: ajudar o utilizador a controlar os seus ganhos e gastos de forma rápida, intuitiva e com um Design System premium (Dark Mode nativo e tipografia Inter).

### O Problema que Resolve
- **Falta de controlo financeiro:** Muitos estudantes não sabem para onde vai o seu dinheiro.
- **Dependência da internet:** As apps existentes exigem ligação constante, o que é um problema em Angola.
- **Privacidade:** Os dados financeiros são sensíveis e não devem ser partilhados com terceiros.

### A Solução
Uma app que funciona como um "livro de contas digital", guardando tudo **apenas no telemóvel do utilizador**, sem servidores, sem APIs bancárias e sem anúncios.

---

## Funcionalidades

- **100% Offline:** Todos os dados (perfil, transações, metas) são guardados localmente via `AsyncStorage`.
- **Dark Mode Nativo:** Design System focado no modo escuro (preto puro e tons de cinza elevados).
- **Registo de Transações:** Entradas (Recebi) e Saídas (Gastei) com categorias visuais.
- **Histórico Inteligente:** Agrupamento por dia, filtros por tipo (Tudo/Recebi/Gastei) e filtro por mês.
- **Análises Gráficas:** Gráficos interativos (Top 5 dias com mais gastos e Gastos por Categoria).
- **Metas Financeiras:** Criação de objetivos de poupança e acompanhamento do progresso.
- **Relatórios em PDF:** Geração de relatórios mensais com o resumo das transações.
- **Sistema de Atualização Próprio:** Notificação de novas versões via GitHub Pages.
- **Doações via Unitel Money:** Apoio ao desenvolvimento do projeto.

---

## Tecnologias Utilizadas

| Camada | Tecnologia |
| :--- | :--- |
| **Framework** | React Native (Expo SDK 57) |
| **Linguagem** | JavaScript (ES6+) |
| **Navegação** | React Navigation v7 (Bottom Tabs + Native Stack) |
| **Armazenamento** | `@react-native-async-storage/async-storage` |
| **Gráficos** | `react-native-gifted-charts` + `react-native-svg` |
| **Design** | Dark Mode, Fontes Inter, Ícones vetoriais |
| **Documentos** | `expo-print` + `expo-sharing` + `expo-file-system` |
| **Build** | EAS Build (APK Universal) |

---

## Estrutura do Projeto

```text
src/
├── components/      # Componentes reutilizáveis (CustomAlert, BalanceCard, etc.)
├── context/         # ThemeContext (cores fixas em Dark Mode)
├── screens/         # Ecrãs (Home, Histórico, Análises, Metas, Perfil, etc.)
├── storage/         # Lógica de AsyncStorage (transações, perfil, metas)
├── theme/           # Paleta de cores e tipografia
└── utils/           # Funções de cálculo, formatação, categorias e PDF
```

---

Como Correr o Projeto Localmente

Pré-requisitos

· Node.js instalado
· Expo Go instalado no telemóvel (Android/iOS) ou um emulador

Passos

1. Clona o repositório:
   ```bash
   git clone https://github.com/lussatimanuel4-max/KzApp.git
   ```
2. Entra na pasta do Front-end:
   ```bash
   cd KzApp
   ```
3. Instala as dependências:
   ```bash
   npm install
   ```
4. Inicia o servidor do Expo:
   ```bash
   npx expo start
   ```
5. Lê o QR Code com a app Expo Go no teu telemóvel.

---

Screenshots

Home - Análises - Categorias - Metas
./docs/screenshot-1.png ./docs/screenshot-2.png ./docs/screenshot-4.png ./docs/screenshot-5.png

---

Contribuições

Este é um projeto pessoal, mas estou aberto a sugestões e feedback. Se encontrares algum bug ou tiveres uma ideia, abre uma Issue no repositório.

---

  Autor

Manuel Lussaty

· GitHub: @lussatimanuel4-max
· Angola 🇦🇴

---

Licença

Este projeto está sob a licença MIT. Consulta o ficheiro LICENSE para mais detalhes.

---

<p align="center">
  Em continum Desenvolvimento
</p>
```

---