# 📋 OrganizaMed

[![Tech Stack](https://skillicons.dev/icons?i=dotnet,cs,nodejs,angular,typescript,postman&perline=8)](https://skillicons.dev)

## 🧪 Sobre o Projeto

Aplicação desenvolvida na  
[Academia do Programador](https://www.academiadoprogramador.net) — Turma 2025.

O objetivo é organizar e gerenciar o cronograma de uma clínica médica, incluindo atendimentos, cirurgias e informações de médicos e pacientes.

---

## 🧱 Funcionalidades

### 👨‍⚕️ Médicos
- Nome  
- CRM  
- Atividades vinculadas  

### 🧑‍🦰 Pacientes
- Nome  
- CPF  
- E-mail  
- Atividades agendadas  

### 🗓️ Atividades Médicas
- Horário de início  
- Horário de término  
- Tipo (consulta ou cirurgia)  
- Paciente associado  
- Médico(s) responsável(eis)  

---

## ⚙️ Requisitos

- **.NET SDK 8+**
- **Node.js 20+**

---

## 🔐 Variáveis de Ambiente

Configuração via **dotnet user-secrets** no projeto `OrganizaMed.WebApi`.

```json
{
  "SQL_CONNECTION_STRING": "{substitua-aqui}",
  "NEWRELIC_LICENSE_KEY": "{substitua-aqui}",
  "JWT_GENERATION_KEY": "{substitua-aqui}",
  "JWT_AUDIENCE_DOMAIN": "https://localhost:4200",
  "CORS_ALLOWED_ORIGINS": "https://localhost:4200"
}
