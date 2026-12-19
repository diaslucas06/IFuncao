# IFuncao

Instruções de instalação, população do banco de dados e execução do projeto.

Este guia detalha a configuração do ambiente, a criação e população do banco de dados SQLite e a execução local do back-end (FastAPI) e do front-end (Next.js) em ambiente **Windows**, utilizando o **PowerShell**.

## Sumário

- [Componentes](#componentes)
- [Pré-requisitos](#pré-requisitos)
- [1. Clonar o repositório](#1-clonar-o-repositório)
- [2. Configurar o ambiente virtual e instalar as dependências do back-end](#2-configurar-o-ambiente-virtual-e-instalar-as-dependências-do-back-end)
- [3. Configurar as variáveis de ambiente (.env)](#3-configurar-as-variáveis-de-ambiente-env)
- [4. Criar/atualizar o banco de dados e executar a carga inicial](#4-criaratualizar-o-banco-de-dados-e-executar-a-carga-inicial)
- [5. Executar o back-end (FastAPI)](#5-executar-o-back-end-fastapi)
- [6. Instalar e executar o front-end (Next.js)](#6-instalar-e-executar-o-front-end-nextjs)

## Componentes

- Brenda Walsh de Medeiros Pereira
- Emilly Mirelly Mariz de Andrade
- Guilherme Saul dos Santos Saraiva
- Lucas Gabriel de Araújo Dias
- Maria Vitória Santos Silva
- Raissa dos Santos Medeiros

## Pré-requisitos

- **Git** instalado e disponível no terminal.
- **Python 3.10 ou superior**, acompanhado do gerenciador `pip` e do módulo `venv`.
- **Node.js 20 ou superior**, com `npm` (compatível com `@types/node: ^20` e Next.js 16, especificados em `next-frontend/package.json`).
- *Opcional* (para inspeção visual do banco e execução de consultas SQL): [DB Browser for SQLite](https://sqlitebrowser.org/), [DBeaver](https://dbeaver.io/) ou uma extensão SQLite no Visual Studio Code.

## 1. Clonar o repositório

No PowerShell, clone o repositório e acesse a pasta raiz do projeto:

```powershell
git clone https://github.com/diaslucas06/ifuncao.git
cd ifuncao
```

> Caso utilize o pacote compactado (`.zip`) do repositório, extraia os arquivos e abra a pasta raiz diretamente no PowerShell.

## 2. Configurar o ambiente virtual e instalar as dependências do back-end

A partir da raiz do projeto, acesse a pasta `backend`, crie o ambiente virtual e ative-o:

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
```

> **Atenção:** se o PowerShell bloquear a execução do script de ativação, libere a política para o usuário atual:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```
>
> Ou, alternativamente, utilize o Prompt de Comando (CMD) executando `venv\Scripts\activate.bat`.

Como o repositório **não possui** um arquivo `requirements.txt` no diretório `backend/`, instale manualmente os pacotes necessários para a API, o mapeamento objeto-relacional, as migrações e o carregamento de variáveis de ambiente:

```powershell
pip install fastapi uvicorn sqlalchemy alembic python-dotenv httpx python-jose
```

Bibliotecas adicionais importadas por `backend/dependencies.py` ou pelos módulos em `backend/routes/` (como pacotes utilizados para geração/validação de tokens JWT e requisições HTTP à API do SUAP) devem ser instaladas no mesmo ambiente virtual caso ainda não estejam presentes.

## 3. Configurar as variáveis de ambiente (.env)

Crie um arquivo chamado `.env` dentro da pasta `backend/` contendo as variáveis lidas por `backend/config.py`, substituindo `SECRET_KEY` por uma chave segura e ajustando os parâmetros conforme o ambiente:

```env
SECRET_KEY=sua_chave_secreta_aqui
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
```

> **Importante:** o valor de `ACCESS_TOKEN_EXPIRE_MINUTES` deve ser obrigatoriamente um **número inteiro**, pois o módulo `config.py` realiza a conversão direta com `int(os.getenv("ACCESS_TOKEN_EXPIRE_MINUTES"))`.

## 4. Criar/atualizar o banco de dados e executar a carga inicial

Todos os comandos desta etapa devem ser executados **dentro da pasta `backend/`**, pois a URL de conexão (`sqlite:///banco.db`) em `models.py` e as importações de `seed.py` (`models` e `dependencies`) são relativas a esse diretório.

### 4.1. Criação do esquema via Alembic

Confirme que a propriedade `sqlalchemy.url` em `backend/alembic.ini` aponta para `sqlite:///banco.db` e execute:

```powershell
alembic upgrade head
```

> O repositório já inclui um arquivo `backend/banco.db` populado. Caso seja necessário recriar o banco completamente do zero a partir da migração inicial `6d499b78299e`, remova ou renomeie o arquivo `banco.db` existente antes de executar `alembic upgrade head`.

### 4.2. População dos dados iniciais

```powershell
python seed.py
```

O script `seed.py` é **idempotente**: antes de inserir, verifica se cada um dos 8 conteúdos cadastrados em `SEEDS` e o conjunto "Simulado 1 - Etapa 1" (questões com `ques_cont_id` nulo e etapa `ETAPA_1`) já existem no banco. Ao final, o terminal exibe as listas:

- `Inseridos:`
- `Ignorados (já existiam):`

### 4.3. Inspeção do banco (opcional)

Para inspecionar os dados ou executar consultas SQL manualmente, abra o arquivo `backend/banco.db` em uma ferramenta compatível com SQLite (como o DB Browser for SQLite ou o DBeaver) e execute as consultas na aba de SQL.

## 5. Executar o back-end (FastAPI)

Com o ambiente virtual (`venv`) ativo dentro de `backend/`, inicie o servidor de desenvolvimento:

```powershell
uvicorn main:app --reload --port 8000
```

Para confirmar o funcionamento da API, acesse <http://localhost:8000/> no navegador. O retorno esperado é:

```json
{"mensagem": "API do IFuncao rodando com sucesso!"}
```

A documentação interativa dos endpoints fica disponível em <http://localhost:8000/docs>.

## 6. Instalar e executar o front-end (Next.js)

Mantenha o terminal do back-end em execução e abra uma **segunda janela do PowerShell** na pasta raiz do repositório:

```powershell
cd next-frontend
npm install
npm run dev
```

> Não é necessário criar um arquivo `.env.local` para o fluxo de autenticação analisado, pois `next-frontend/utils/auth.ts` realiza requisições diretamente para `http://localhost:8000/auth/perfil` e a configuração de CORS em `backend/main.py` libera a origem `http://localhost:3000`.

Com os dois servidores em execução, acesse a aplicação em <http://localhost:3000>.

## Resumo dos endereços

| Serviço                    | URL                          |
| -------------------------- | ---------------------------- |
| Front-end (Next.js)        | http://localhost:3000        |
| API (FastAPI)              | http://localhost:8000        |
| Documentação da API (Docs) | http://localhost:8000/docs   |
