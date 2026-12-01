# Back-end Eventos Climáticos

API REST desenvolvida em **Node.js** e **Express** para gerenciamento de usuários e registros de eventos climáticos, utilizando conexão com banco de dados relacional via `../db`.

## Tecnologias utilizadas

* **Node.js**
* **Express** (`express.Router()`)
* **Banco de dados SQL** (compatível com funções como `password()` e `AVG()`, ex.: MySQL/MariaDB)

## Estrutura do projeto

```text
.
├── routes.js
└── src/
    └── controllers/
        ├── usuario.js
        └── evento.js
```

> **Nota:** Certifique-se de que o caminho `require('./controllers/...')` nas rotas e `require('../db')` nos controllers correspondam à localização exata dos arquivos no seu diretório.

## Configuração e execução

1. Instale as dependências do projeto:
   ```bash
   npm install express
   ```
   *(Instale também o driver do seu banco de dados, caso ainda não esteja instalado, e configure o arquivo `db.js`.)*

2. Garanta que as tabelas `usuario` e `evento` existam no banco de dados com os campos esperados pelos controllers:
   * **`usuario`**: `id`, `nome`, `email`, `senha`
   * **`evento`**: `id`, `usuarioId`, `cidade`, `tipoEvento`, `temperaturaMaxima`, `nivelImpacto`

3. Inicie o servidor da aplicação (ex.: `node index.js` ou `node app.js`).

## Endpoints da API

### Status

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/` | Verifica se a API está respondendo |

### Usuários

| Método | Rota | Descrição | Corpo / Parâmetros |
| :--- | :--- | :--- | :--- |
| `POST` | `/usuarios/login` | Autentica um usuário por e-mail e senha | Body: `{ "email": "...", "senha": "..." }` |
| `POST` | `/usuarios` | Cadastra um novo usuário | Body: `{ "nome": "...", "email": "...", "senha": "..." }` |
| `GET` | `/usuarios` | Lista todos os usuários cadastrados | — |
| `PUT` | `/usuarios/:id` | Atualiza nome, e-mail e senha de um usuário | Param: `id` / Body: `{ "nome": "...", "email": "...", "senha": "..." }` |
| `DELETE` | `/usuarios/:id` | Remove um usuário pelo ID | Param: `id` |

### Eventos Climáticos

| Método | Rota | Descrição | Corpo / Parâmetros |
| :--- | :--- | :--- | :--- |
| `POST` | `/eventos` | Cadastra um novo evento climático | Body: `{ "usuarioId": 1, "cidade": "...", "tipoEvento": "...", "temperaturaMaxima": 35, "nivelImpacto": "..." }` |
| `GET` | `/eventos` | Lista todos os eventos climáticos | — |
| `GET` | `/eventos/resumo` | Retorna a média de `temperaturaMaxima` e a lista de eventos | — |
| `PATCH` | `/eventos/:id` | Atualiza parcialmente os campos enviados no corpo | Param: `id` / Body: campos do evento |
| `DELETE` | `/eventos/:id` | Remove um evento pelo ID | Param: `id` |

## Exemplos de requisição

### Cadastrar evento (`POST /eventos`)

```json
{
  "usuarioId": 1,
  "cidade": "São Paulo",
  "tipoEvento": "Onda de calor",
  "temperaturaMaxima": 36.5,
  "nivelImpacto": "Alto"
}
```

### Resposta de resumo (`GET /eventos/resumo`)

```json
{
  "media": [
    { "Temperaturas medias": 36.5 }
  ],
  "eventos": [
    {
      "id": 1,
      "usuarioId": 1,
      "cidade": "São Paulo",
      "tipoEvento": "Onda de calor",
      "temperaturaMaxima": 36.5,
      "nivelImpacto": "Alto"
    }
  ]
}
```

## Observações de manutenção do código

* A função SQL `password(?)` é específica de versões antigas do MySQL/MariaDB; em versões mais recentes ou em produção, considere utilizar `bcryptjs` ou `argon2` na aplicação.
* No `GET /usuarios`, `SELECT * FROM usuario;` retorna todas as colunas da tabela; avalie restringir as colunas para não expor hashes de senha.
* No `PATCH /eventos/:id`, as chaves de `req.body` são usadas diretamente na montagem do `SET` da query SQL — valide os nomes dos campos permitidos para evitar colunas inválidas ou injeção.# sesi_pbe1_aula09_eventos_climaticos_2026
