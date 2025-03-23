# Estrutura do Projeto

### Para garantir organização e escalabilidade, seguimos uma estrutura modular para o app:

* assets/ → Armazena imagens, ícones e fontes usadas no app.

* components/ → Componentes reutilizáveis como botões, inputs e cards.

* contexts/ → Se usarmos Context API, os providers ficam aqui.

* hooks/ → Hooks personalizados, como useAuth, useFetch, etc.

* navigation/ → Configuração do react-navigation para gerenciar telas.

* screens/ → As telas do app (ex: Home.tsx, Profile.tsx, Agendamento.tsx).

* services/ → Comunicação com API, Firebase, notificações push, etc.

* storage/ → Persistência de dados local com AsyncStorage ou SQLite.

* styles/ → Estilos globais e temas (separação de estilos facilita manutenção).

* utils/ → Funções auxiliares como formatação de datas e validação de inputs.

* types/ → Definição de tipos se usarmos TypeScript (ex: User.ts, Pet.ts).

Essa estrutura modular facilita a escalabilidade e manutenção do projeto.