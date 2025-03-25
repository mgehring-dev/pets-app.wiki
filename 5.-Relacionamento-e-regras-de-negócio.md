# Relacionamento

**1. Usuário → Pet (1:N)**

Um usuário pode ter vários pets, mas um pet pertence a um único usuário.

**2. Pet → Vacinação (1:N)**

Um pet pode ter várias vacinas registradas.

**3. Pet → Vermífugo (1:N)** 

Um pet pode ter vários registros de vermífugo.

**4. Pet → Agendamentos (1:N)**

Um pet pode ter várias consultas, banhos e tosas agendadas.

**5. Vacinação/Vermífugo → Notificação (1:N)**

Cada dose de vacina/verme pode gerar lembretes futuros.

# Regras de negócio (MVP)
* O usuário só pode visualizar e agendar serviços para seus próprios pets.

* Cada vacina tem uma data de validade, e o sistema precisa notificar o usuário antes de vencer.

* Vermífugos também precisam de lembretes periódicos.

* Um agendamento só pode ser marcado se a data/hora estiver disponível.