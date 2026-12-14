# FreeChat

O FreeChat cria salas temporárias para conversas em tempo real. A proposta do projeto é não manter o conteúdo das conversas: as mensagens são transmitidas por WebSocket e ficam apenas na memória dos clientes conectados.

![Tela inicial](./assets/home.png)
<br>
<sub>Tela inicial da aplicação</sub>

## Sobre a aplicação

Cada participante escolhe um apelido temporário. Uma pessoa cria uma sala e compartilha o código de acesso com outra; quando a segunda pessoa entra, a conversa acontece em tempo real. O anfitrião pode encerrar a sala pela interface.

**Estado atual da persistência:** mensagens não são gravadas no banco. Usuários e salas, porém, são armazenados em `backend/freechat.db` (SQLite) e removidos quando o anfitrião encerra a sala. Portanto, a persistência de todos os dados ainda não é temporária no sentido estrito.

## Rotas da aplicação

| Rota | Descrição |
| --- | --- |
| `/` | Escolher um apelido temporário. |
| `/create` | Criar uma sala ou seguir para a entrada em uma sala. |
| `/join` | Informar o código de uma sala existente. |
| `/chat` | Conversar e, para o anfitrião, encerrar a sala. |

## API

O backend oferece estas rotas HTTP:

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/api/user/create` | Criar um usuário temporário. |
| `GET` | `/api/user/{user_id}` | Consultar o apelido do usuário. |
| `POST` | `/api/chat/create` | Criar uma sala para o anfitrião. |
| `POST` | `/api/chat/join` | Entrar em uma sala usando o código. |
| `GET` | `/api/chat/{chat_id}` | Consultar os dados e o estado da sala. |
| `DELETE` | `/api/chat/{chat_id}?user_id={user_id}` | Encerrar a sala e remover seus usuários. Disponível ao anfitrião. |
| `WS` | `/ws/chat/{chat_id}?userId={user_id}` | Conectar ao WebSocket e transmitir mensagens em tempo real. |

## Requisitos

- Python 3.10 ou superior
- Node.js e npm

## Desenvolvimento local

### Backend

Na raiz do projeto, crie e ative um ambiente virtual e instale as dependências:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

O backend inicia em `http://localhost:8000`; a documentação interativa da API fica em `http://localhost:8000/docs`. O arquivo SQLite é criado no diretório de execução do backend.

### Frontend

Em outro terminal:

```bash
cd frontend
npm install
```

Configure `VITE_API_URL` no arquivo `.env.development` para apontar à API local:

```env
VITE_API_URL=http://localhost:8000
```

Inicie a aplicação:

```bash
npm run dev
```

O Vite disponibiliza a interface em `http://localhost:5173`.

## Build

Para gerar os arquivos estáticos de produção do frontend:

```bash
cd frontend
npm run build
```

Os arquivos gerados ficam em `frontend/dist`. O backend Python não possui etapa de build; para executá-lo em produção, instale `backend/requirements.txt` no ambiente de implantação e inicie o servidor ASGI com Uvicorn.
