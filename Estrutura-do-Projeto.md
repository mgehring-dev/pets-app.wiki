# Estrutura do Projeto

Para garantir organização e escalabilidade, seguimos uma estrutura modular para o app:

📂 app-clinica-vet
 ├── 📂 src
 │   ├── 📂 assets         # Ícones, imagens e fontes
 │   ├── 📂 components     # Componentes reutilizáveis
 │   ├── 📂 contexts       # Context API (caso usemos)
 │   ├── 📂 hooks          # Hooks personalizados
 │   ├── 📂 navigation     # Configuração das rotas
 │   ├── 📂 screens        # Telas principais do app
 │   ├── 📂 services       # APIs, Firebase, notificações
 │   ├── 📂 storage        # AsyncStorage, banco de dados local
 │   ├── 📂 styles         # Estilos globais ou theme
 │   ├── 📂 utils          # Funções auxiliares
 │   ├── 📂 types          # Definições de tipos (se usarmos TypeScript)
 │   ├── App.tsx          # Arquivo principal do app
 ├── .gitignore           # Arquivos a serem ignorados pelo Git
 ├── package.json         # Dependências e scripts do projeto
 ├── tsconfig.json        # Configuração do TypeScript (se aplicável)
 ├── README.md            # Documentação inicial

📌 Explicação das pastas principais

assets/ → Armazena imagens, ícones e fontes usadas no app.

components/ → Componentes reutilizáveis como botões, inputs e cards.

contexts/ → Se usarmos Context API, os providers ficam aqui.

hooks/ → Hooks personalizados, como useAuth, useFetch, etc.

navigation/ → Configuração do react-navigation para gerenciar telas.

screens/ → As telas do app (ex: Home.tsx, Profile.tsx, Agendamento.tsx).

services/ → Comunicação com API, Firebase, notificações push, etc.

storage/ → Persistência de dados local com AsyncStorage ou SQLite.

styles/ → Estilos globais e temas (separação de estilos facilita manutenção).

utils/ → Funções auxiliares como formatação de datas e validação de inputs.

types/ → Definição de tipos se usarmos TypeScript (ex: User.ts, Pet.ts).

Essa estrutura modular facilita a escalabilidade e manutenção do projeto.