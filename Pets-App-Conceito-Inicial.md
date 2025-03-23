## Esboço:
app pra clínica 

que fosse tipo uma carteirinha de vacínação 
com coisa de vermifogo e tals
que lembrasse a pessoa de tals data precisa fazer a vacina, tem que fazer um checkup,

ter agenda e alerta

ser possível marcar horário de banho e tosa, marcar consulta

## Itens definidos:

✅ Plataforma: Mobile (Android/iOS)

✅ Tecnologias: React Native (Expo, inicialmente)
* Outras pessoas podem testar meu app com Expo?
* Sim! Você pode compartilhar o app para testes sem publicar na loja:

* Usando o Expo Go (só precisa compartilhar o link).

* Quando quiser permitir testes para outras pessoas, podemos configurar algo como TestFlight (iOS) ou distribuição de APK para Android sem precisar publicar na loja.

✅ Backend: .NET, Offline first, 
* Banco de dados local (SQLite, Dados estruturados (listas de vacinas, consultas), Melhor para dados offline que precisam ser sincronizados).
* Sincronização automática quando a internet voltar.

# Resumo até agora
* ✅ Frontend: React Native (começando com Expo, testando depois o React Native CLI se necessário)
* ✅ Backend: .NET
* ✅ Banco de dados: SQL Server (para armazenar os dados principais no backend)
* ✅ Armazenamento local: SQLite (para suporte offline-first no app)
* ✅ Autenticação: OAuth 2.0 (para segurança dos dados, seguindo ISO 25010)
