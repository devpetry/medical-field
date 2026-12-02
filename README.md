# MedicalField

Prontuário eletrônico de emergência **offline-first**: o socorrista registra o atendimento mesmo sem internet, e os dados sincronizam com o servidor central quando a conexão volta.

Trabalho final da disciplina Arquiteturas de Software (Univates, 2026/B).

![Java](https://img.shields.io/badge/Java_21-Spring_Boot_3-orange)
![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![Python](https://img.shields.io/badge/Python_3.12-FastAPI-yellow)
![React](https://img.shields.io/badge/React-Electron_%7C_Vite-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-SQLite-purple)

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Como o sistema funciona](#como-o-sistema-funciona)
- [Arquitetura](#arquitetura)
- [Padrões de projeto](#padrões-de-projeto)
- [Documentação](#documentação)
- [Como executar](#como-executar)
- [Implantação na VM](#implantação-na-vm)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Autor](#autor)

## Sobre o projeto

Equipes de SAMU, rodovias e resgate atendem pacientes em lugares onde a internet é instável ou não existe. Mesmo assim, sinais vitais, nível de consciência, triagem e medicamentos precisam ser registrados na hora.

O MedicalField resolve isso com uma arquitetura **offline-first**: o cliente desktop da ambulância grava tudo num banco local (SQLite) e guarda cada alteração numa fila de envio (Outbox). Quando a conexão volta, a fila é enviada sozinha ao servidor, que resolve conflitos entre aparelhos e guarda tudo no PostgreSQL. No hospital, o portal administrativo lista os atendimentos, gera a ficha em PDF e a envia por e-mail.

## Funcionalidades

- **Registro offline completo:** pessoa, prontuário e atendimento com sinais vitais, escala de Glasgow, triagem (Manchester e START) e medicações.
- **Sincronização automática** quando a conexão volta, com **idempotência** (um reenvio não duplica dados) e **resolução de conflitos** por tipo de dado.
- **Validação clínica** no cliente e de novo no servidor: Glasgow dentro da faixa, dose acima do máximo com confirmação, entre outras regras.
- **Login offline:** o último login online fica guardado para o socorrista entrar sem rede.
- **Portal administrativo:** cadastros, prontuários, atendimentos, auditoria e e-mails enviados (somente perfil ADMIN).
- **Ficha de atendimento em PDF** e **envio por e-mail** com a ficha em anexo.
- **Rotas autenticadas com JWT** e **log de acesso** de toda requisição nos três serviços.
- **Simulador de rede** no cliente, para demonstrar a perda e o retorno da conexão.

## Como o sistema funciona

O caminho de um atendimento, do registro na ambulância até o e-mail com a ficha.

### 1. O socorrista entra no cliente desktop

O login vai ao **auth-service** (Node.js), que confere a senha (bcrypt) e devolve um token JWT válido por 12 horas. A primeira sincronização copia para o SQLite local os pacientes, os atendimentos e os medicamentos do servidor.

| Login | Pacientes copiados para o dispositivo |
| --- | --- |
| ![Login do cliente](docs/telas/cliente-login.png) | ![Pacientes no dispositivo](docs/telas/cliente-pacientes.png) |

### 2. Sem internet, o atendimento é registrado normalmente

Com a chave **Simular Conectividade** em *Offline*, o atendimento segue um assistente de sete etapas: pessoa, prontuário, atendimento, sinais vitais, Glasgow, triagem e medicação. Nenhuma requisição sai do aparelho.

| Nova pessoa | Sinais vitais |
| --- | --- |
| ![Cadastro de pessoa offline](docs/telas/cliente-nova-pessoa.png) | ![Sinais vitais](docs/telas/cliente-sinais-vitais.png) |

| Escala de Glasgow | Triagem (Manchester e START) |
| --- | --- |
| ![Glasgow](docs/telas/cliente-glasgow.png) | ![Triagem](docs/telas/cliente-triagem.png) |

| Conduta e medicação | Atendimento registrado |
| --- | --- |
| ![Medicação](docs/telas/cliente-medicacao.png) | ![Atendimento salvo](docs/telas/cliente-atendimento-salvo.png) |

### 3. Cada gravação entra na fila de envio (Outbox)

O registro e o item da fila são gravados **na mesma transação** do SQLite. A tela de pendências mostra a Outbox, com a pessoa, o prontuário e o atendimento aguardando envio, e o log local das ações feitas offline.

![Outbox com três itens pendentes](docs/telas/cliente-pendencias-offline.png)

### 4. A conexão volta e a sincronização acontece sozinha

O monitor de conectividade percebe a volta da rede e dispara a sincronização. O cliente envia a fila na ordem pessoa → prontuário → atendimento. O **clinical-service** (Java) confere a chave de idempotência e a versão de cada registro, resolve conflitos se houver e grava no PostgreSQL. As pendências zeram e o atendimento aparece como sincronizado.

![Atendimento sincronizado](docs/telas/cliente-atendimento-sincronizado.png)

### 5. O atendimento aparece no portal

O portal administrativo (React) só aceita o perfil ADMIN. O atendimento registrado sem internet aparece com a marca **criado offline**.

| Login do portal | Atendimentos |
| --- | --- |
| ![Login do portal](docs/telas/portal-login.png) | ![Lista de atendimentos](docs/telas/portal-atendimentos.png) |

| Pessoas | Prontuários |
| --- | --- |
| ![Pessoas](docs/telas/portal-pessoas.png) | ![Prontuários](docs/telas/portal-prontuarios.png) |

| Medicamentos | Profissionais |
| --- | --- |
| ![Medicamentos](docs/telas/portal-medicamentos.png) | ![Profissionais](docs/telas/portal-profissionais.png) |

### 6. Ficha em PDF e envio por e-mail

No detalhe do atendimento, o **document-service** (Python) pede os dados ao clinical-service com o mesmo token do usuário, desenha a ficha com ReportLab e a envia por e-mail (SMTP) com o PDF em anexo. Cada envio fica registrado.

| Detalhe do atendimento e envio | Ficha de atendimento (PDF) |
| --- | --- |
| ![Detalhe e envio por e-mail](docs/telas/portal-atendimento-detalhe.png) | ![Ficha em PDF](docs/telas/ficha-pdf.png) |

![E-mails enviados](docs/telas/portal-emails.png)

### 7. Auditoria

Toda requisição aos três serviços entra no log de acesso (data e hora, IP, profissional, rota, status e tempo). Cada item sincronizado gera um evento, com a estratégia de conflito usada quando houver.

| Logs de acesso | Eventos de sincronização |
| --- | --- |
| ![Logs de acesso](docs/telas/portal-auditoria.png) | ![Eventos de sincronização](docs/telas/portal-auditoria-sync.png) |

## Arquitetura

![Arquitetura do MedicalField](apresentacao/diagramas/01-arquitetura.png)

| Componente | Responsabilidade | Tecnologia |
| --- | --- | --- |
| Cliente desktop | Registro offline, Outbox e sincronização | Electron · React · TypeScript · SQLite (`node:sqlite`) |
| Portal | Administração, PDF e e-mail | React · Vite · TypeScript |
| Nginx | Porta 80: serve o portal e repassa `/api` para cada serviço | Nginx |
| auth-service | Login, emissão do JWT e profissionais | Node.js 20 · Express |
| clinical-service | Pessoas, prontuários, atendimentos, sincronização e auditoria | Java 21 · Spring Boot 3 · Flyway |
| document-service | Ficha em PDF e envio por e-mail | Python 3.12 · FastAPI · ReportLab |
| Banco central | Um schema e um usuário por serviço | PostgreSQL |

Os três serviços validam o mesmo JWT sozinhos, sem consultar o auth-service. Nenhum serviço lê o banco de outro: o document-service pede os dados ao clinical-service pela API.

## Padrões de projeto

![Serviços, linguagens e padrões](apresentacao/diagramas/24-servicos-e-padroes.png)

| Padrão | Onde | Para quê |
| --- | --- | --- |
| Repository | [`client/src/main/repositories.ts`](client/src/main/repositories.ts) e Spring Data | Isolar o acesso aos dados; a tela nunca escreve SQL |
| Transactional Outbox | [`client/src/main/core.ts`](client/src/main/core.ts) e `OutboxRepository` | Gravar o dado e a fila de envio na mesma transação |
| Observer | [`client/src/main/connectivity.ts`](client/src/main/connectivity.ts) | Disparar a sincronização quando a rede volta |
| Strategy | [`clinical/sync/MergeStrategy.java`](services/clinical-service/src/main/java/br/univates/medicalfield/clinical/sync/MergeStrategy.java) | Uma regra de conflito por tipo de dado (LastWriteWins, AppendOnlyMerge, ServerWins) |
| Factory | [`clinical/sync/MergeStrategyFactory.java`](services/clinical-service/src/main/java/br/univates/medicalfield/clinical/sync/MergeStrategyFactory.java) | Escolher a estratégia pela entidade |
| Adapter | [`document-service/app/email_sender.py`](services/document-service/app/email_sender.py) | Enviar e-mail por SMTP ou gravar em arquivo, sem mudar o serviço |
| Chain of Responsibility | Middlewares e filtros dos três serviços | Log de acesso → autenticação → permissão, antes da regra de negócio |

Cada padrão tem dois diagramas, a estrutura e o código, em [`apresentacao/diagramas/`](apresentacao/README.md#diagramas) (imagens 10 a 23).

## Documentação

| Assunto | Onde |
| --- | --- |
| APIs e endpoints | Swagger em <http://177.44.248.75/docs/> (fonte em [`portal/public/docs/openapi.yaml`](portal/public/docs/openapi.yaml)) e coleção do Postman em [`postman/`](postman) |
| Banco do servidor | [`02-banco-servidor`](apresentacao/diagramas/02-banco-servidor.png) e as migrações de cada serviço |
| Banco local do cliente | [`03-banco-local-sqlite`](apresentacao/diagramas/03-banco-local-sqlite.png) |
| Sincronização e conflitos | [`05-sincronizacao`](apresentacao/diagramas/05-sincronizacao.png) e [`06-conflito`](apresentacao/diagramas/06-conflito.png) |
| Explicação completa do sistema | [`apresentacao/GUIA-DE-DEMONSTRACAO.md`](apresentacao/GUIA-DE-DEMONSTRACAO.md) |
| Roteiro de testes (17 passos) | [`apresentacao/ROTEIRO-DA-APRESENTACAO.md`](apresentacao/ROTEIRO-DA-APRESENTACAO.md) |

## Como executar

### Pré-requisitos

- Java 21 e Maven
- Node.js 20 ou superior
- Python 3.12
- PostgreSQL 16 ou superior (ou Docker)

### Contas de teste

O [`db/seed.sql`](db/seed.sql) cria os profissionais abaixo, todos com a mesma senha de teste. A senha não fica no repositório: ela é entregue à parte. No Postman, preencha a variável `senha` da coleção.

| Registro | Tipo | Perfil |
| --- | --- | --- |
| `CRM-RS 12345` | CRM | Socorrista (Ana Souza) |
| `COREN-RS 5521` | COREN | Socorrista (Bruno Alves) |
| `SOC-0042` | SOCORRISTA | Socorrista (Carla Dias) |
| `CRM-RS 99999` | CRM | Administrador |

### Passo a passo

1. **Banco.** Suba um PostgreSQL de desenvolvimento e crie o banco, os schemas e os usuários:

   ```bash
   docker run -d --name mf-postgres -e POSTGRES_PASSWORD=admin -p 127.0.0.1:55432:5432 postgres:16
   docker cp db/init.sql mf-postgres:/tmp/init.sql
   docker exec mf-postgres psql -U postgres -v auth_pw=mf_auth_dev -v clinical_pw=mf_clinical_dev -v document_pw=mf_document_dev -f /tmp/init.sql
   ```

2. **Configuração.** Em cada serviço, copie `.env.example` para `.env` e ajuste `DB_URL`, `DB_PASSWORD` e `JWT_SECRET`. O `JWT_SECRET` deve ser o mesmo nos três serviços, com 32 caracteres ou mais.

3. **Serviços**, nesta ordem (o clinical-service cria o schema `audit`):

   ```bash
   cd services/clinical-service && mvn -DskipTests package && set -a && . ./.env && set +a && java -jar target/clinical-service.jar
   ```

   ```bash
   cd services/auth-service && npm install && npm start
   ```

   ```bash
   cd services/document-service && python3 -m venv .venv && .venv/bin/pip install -r requirements.txt && .venv/bin/python run.py
   ```

4. **Dados de exemplo:**

   ```bash
   docker cp db/seed.sql mf-postgres:/tmp/seed.sql && docker exec mf-postgres psql -U postgres -d medicalfield -f /tmp/seed.sql
   ```

5. **Portal.** Em desenvolvimento, o Vite faz o papel do Nginx:

   ```bash
   cd portal && npm install && npm run dev
   ```

   Acesse <http://localhost:5173>.

6. **Cliente desktop:**

   ```bash
   cd client && npm install && npm run build && API_URL=http://localhost:5173/api npm start
   ```

   Variáveis opcionais: `DEVICE_ID` (identificação do dispositivo, por exemplo `amb-03`) e `MF_DB` (arquivo do SQLite).

No document-service, `EMAIL_ADAPTER=file` grava os e-mails como `.eml` em `EMAIL_DIR`, sem precisar de servidor SMTP. Para enviar de verdade, use `EMAIL_ADAPTER=smtp` com as credenciais do provedor.

### Executável do cliente

As [Releases](https://github.com/devpetry/medical-field/releases) trazem o cliente pronto, já apontando para a VM:

- **Linux:** `MedicalField-1.0.0.AppImage` junto com `abrir-medicalfield.sh`. Abra com `./abrir-medicalfield.sh`; o script funciona mesmo sem a biblioteca FUSE e com o sandbox do Chromium bloqueado.
- **Windows:** `.exe` portátil, sem instalação.

Para outro servidor ou dispositivo: `./abrir-medicalfield.sh --api=http://<ip>/api --dispositivo=amb-03`. Para gerar localmente: `cd client && npm run appimage` (ou `npm run exe`). O GitHub Actions gera os dois a cada push na `main` que altere o `client/`.

## Implantação na VM

Na VM não há contêineres: os serviços rodam no `systemd` e o Nginx atende na porta 80. Com os `.env` preenchidos:

```bash
sudo ./deploy/install.sh
```

```bash
sudo -u postgres psql -d medicalfield -f db/seed.sql
```

O `install.sh` cria o banco e os usuários, compila e instala os três serviços em `/opt/medicalfield`, publica o portal em `/var/www/medicalfield` e configura o Nginx ([`deploy/nginx/medicalfield.conf`](deploy/nginx/medicalfield.conf)).

Com a VM já instalada:

| Script | O que faz |
| --- | --- |
| `deploy/atualizar.sh` | Atualiza o código sem tocar nos dados nem nos `.env` |
| `deploy/verificar.sh` | Confere portal, Swagger, autenticação, perfis, rotas e PDF (`MF_SENHA=<senha de teste> ./deploy/verificar.sh`) |
| `deploy/zerar.sh` | Volta os dados ao início do roteiro de testes |

## Estrutura do repositório

```
medical-field/
├── client/                 Cliente desktop (Electron + React + SQLite)
├── portal/                 Portal administrativo (React + Vite) e Swagger em public/docs
├── services/
│   ├── auth-service/       Login e JWT (Node.js + Express)
│   ├── clinical-service/   Dados clínicos e sincronização (Java + Spring Boot)
│   └── document-service/   PDF e e-mail (Python + FastAPI)
├── db/                     init.sql (banco, schemas, usuários) e seed.sql (dados de exemplo)
├── deploy/                 Nginx, unidades systemd e scripts da VM
├── postman/                Coleção e ambientes do Postman
├── docs/telas/             Capturas de tela usadas neste README
└── apresentacao/           Roteiro de testes, guia de demonstração e diagramas
```

## Autor

João Augusto Petry · Univates · Arquiteturas de Software, 2026/B
