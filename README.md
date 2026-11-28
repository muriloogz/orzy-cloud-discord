# Orzy - Orquestrador de Cloud SaaS & Bot Discord

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Discord.js](https://img.shields.io/badge/Discord.js-v14-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-ARM_SDK-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

> 🔒 **Projeto Proprietário (Vitrine / Showcase):**  
> Este repositório serve como documentação de arquitetura e portfólio técnico. O código-fonte integral do bot e da automação de infraestrutura é privado.

Plataforma completa de **Orquestração de Cloud SaaS integrada nativamente ao Discord**. Conecta clientes à infraestrutura da Microsoft Azure com provisionamento instantâneo, controle de filas, painel interativo de gerenciamento e automação de pagamentos.

---

## 🏛️ Arquitetura do Sistema

```
[ Usuário no Discord ]
         │
         ▼ (Interações: Botões, Modais, Menus)
[ Discord.js v14 Gateway & Guards ]
         │
         ├──► [ Camada de Negócio: Filas, Estoque, Cotas de vCPU ]
         ├──► [ Banco de Dados: PostgreSQL via Prisma ORM ]
         └──► [ Provedor Cloud: AzureCloudService / MockCloudService ]
                      │
                      ▼ (Azure ARM SDK)
         [ Máquinas Virtuais (VMs) & Snapshots ]
```

- **Clean Architecture & Inversão de Dependências:** O sistema utiliza interfaces desacopladas (`ICloudProvider`), permitindo rodar tanto em modo de produção na Azure quanto em modo simulado (`MockCloudService`) para desenvolvimento e testes.
- **Gerenciador de Cotas Automático:** Monitoramento contínuo de cotas de vCPU e limites de instâncias Spot na nuvem.
- **Controle de Acesso Remoto:** Integração preparada para streaming de baixa latência (**Sunshine / Moonlight**) ideal para Cloud Gaming e Workstations.

---

## ⚡ Principais Funcionalidades

- **☁️ Provisionamento Automático na Nuvem:** Criação, inicialização, redimensionamento de disco e desligamento de VMs instantaneamente via Azure Compute SDK.
- **🕒 Sistema Inteligente de Filas:** Gerenciamento automatizado de clientes aguardando disponibilidade de infraestrutura.
- **🛡️ Painel Administrativo Completo:** Gestão completa de máquinas (ligar, pausar, deletar, prolongar tempo, associar IP) diretamente por modais e selects interativos no Discord.
- **💳 Integração com Gateways de Pagamento:** Suporte a fluxos de cobrança automatizados via Webhooks e WebSockets.
- **🗄️ Persistência de Dados Robusta:** Histórico de transações, tempo contratado, auditoria de logs e status de instâncias salvos no PostgreSQL.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** TypeScript / Node.js
- **Bot Framework:** Discord.js v14
- **Cloud SDK:** `@azure/arm-compute`, `@azure/arm-network`, `@azure/arm-quota`, `@azure/identity`
- **Banco de Dados & ORM:** PostgreSQL + Prisma ORM
- **Pagamentos & Eventos:** WebSocket (`ws`), Axios

---

> Desenvolvido por **Murilo Gonzaga** como solução completa de infraestrutura e automação.
