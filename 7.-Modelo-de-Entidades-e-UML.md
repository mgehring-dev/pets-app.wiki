# Usuario

* Id: Guid (PK)

* Nome: string

* Email: string

* Pets: ICollection<Pet> – Relação 1:N (um usuário pode ter vários pets)

# Pet

* Id: Guid (PK)

* Nome: string

* DataNascimento: DateTime? (opcional)

* UsuarioId: Guid (FK para Usuario)

* Usuario: Usuario (navegação)

* Agendamentos: ICollection<Agendamento> – Relação 1:N

# Agendamento

* Id: Guid (PK)

* Tipo: TipoAgendamento (enum – ex.: Banho, Tosa, Consulta, Vacinacao, AplicacaoVermifugo)

* DataHora: DateTime

* Observacoes: string? (opcional)

* Status: string – ex.: "Agendado", "Confirmado", "Cancelado"

* PetId: Guid (FK para Pet)

* Pet: Pet (navegação)

* Notificacoes: ICollection<Notificacao> – Relação 1:N

# Notificacao

* Id: Guid (PK)

* Mensagem: string

* DataCriacao: DateTime

* Lida: bool

* AgendamentoId: Guid? (FK opcional para Agendamento)

# Enum TipoAgendamento

* Banho

* Tosa

* Consulta

* Vacinacao

* AplicacaoVermifugo

# UML

![image](https://github.com/user-attachments/assets/29a5ab91-67d9-4c5e-aba0-18888945a537)

# Código UML 
* Link do PlantText UML (https://www.planttext.com/)

@startuml
skinparam classAttributeIconSize 0

' Enum para TipoAgendamento
enum TipoAgendamento {
  Banho
  Tosa
  Consulta
  Vacinacao
  AplicacaoVermifugo
}

' Entidades

class Usuario {
  +Guid Id
  +string Nome
  +string Email
  +ICollection<Pet> Pets
}

class Pet {
  +Guid Id
  +string Nome
  +DateTime? DataNascimento
  +Guid UsuarioId
  +ICollection<Agendamento> Agendamentos
}

class Agendamento {
  +Guid Id
  +TipoAgendamento Tipo
  +DateTime DataHora
  +string? Observacoes
  +string Status
  +Guid PetId
  +ICollection<Notificacao> Notificacoes
}

class Notificacao {
  +Guid Id
  +string Mensagem
  +DateTime DataCriacao
  +bool Lida
  +Guid? AgendamentoId
}

' Relacionamentos
Usuario "1" -- "0..*" Pet : possui >
Pet "1" -- "0..*" Agendamento : agenda >
Agendamento "1" -- "0..*" Notificacao : gera >

' Relacionamento FKs (opcional para deixar claro)
Pet --> Usuario : UsuarioId
Agendamento --> Pet : PetId
Notificacao --> Agendamento : AgendamentoId

@enduml



