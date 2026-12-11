# Cadastro de Pessoas e Médicos

Sistema web de cadastro feito na disciplina de **Programação Web**. Tem cadastro de pessoas,
cadastro de médicos com CRM e uma escala de atendimento em calendário, em que se escolhe quais
médicos atendem em cada dia.

O frontend e o backend são separados e se comunicam por uma API JSON. Não usa framework: é só
HTML, CSS, JavaScript, PHP, SQLite e Docker.

> **Aluna:** _Maria Eduarda Edvirgem Ribeiro Bastos_
> **Disciplina:** Programação Web

---

## O que foi feito


| # | Alteração | Onde |
| - | --------- | ---- |
| 1 | `*` vermelho nos campos obrigatórios (**nome completo, CPF e nome da genitora**) e legenda "Campos obrigatórios". O RG passou a ser opcional. | Tela 1 |
| 2 | A lista de pessoas mostra no máximo **20 por página**, com os botões Anterior, 1, 2, 3 e Próxima. | Tela 1 |
| 3 | **Barra de pesquisa** por nome, que ignora acentos e maiúsculas ("julia" encontra "Júlia"). | Telas 1 e 2 |
| 4 | **Seta** no meio do lado direito da tela, que leva para a tela 2. Na tela 2, uma seta à esquerda volta para a tela 1. | Telas 1 e 2 |
| 5 | Nova página com o mesmo cadastro, mas com **CRM** (obrigatório, `*`) no lugar do RG. | Tela 2 |
| 6 | **Calendário do ano** embaixo de "Médicos cadastrados", mostrando 4 meses por vez. Para ver os outros, rola para o lado. | Tela 2 |
| 7 | Clicando num dia, abre uma janela com os **médicos cadastrados para marcar** quem atende. Os dias com médico ficam verdes e mostram quantos são. | Tela 2 |
| 8 | Correção de erros e melhorias no código original (lista abaixo). | Projeto todo |

### Erros encontrados e corrigidos

A descrição completa de cada um está em [`ERROS_ENCONTRADOS.md`](ERROS_ENCONTRADOS.md).

| Erro | Correção |
| ---- | -------- |
| O `entrypoint.sh` ignorava o `CMD` do Dockerfile | passou a repassar os argumentos com `"$@"` |
| Nome com acento colado de outro lugar (forma decomposta) era recusado | a regra do nome aceita marcas de acento (`\p{M}`) |
| O frontend e o backend contavam o tamanho do nome de formas diferentes | o frontend conta caracteres igual ao `mb_strlen` |
| O índice de nome não era usado pela listagem | o índice foi recriado com `COLLATE NOCASE` |
| O RG era obrigatório no código, mas não é um campo obrigatório | o RG virou opcional e os obrigatórios ganharam `*` |
| As mensagens de informação nunca sumiam da tela | elas somem sozinhas depois de alguns segundos |
| A lista não tinha limite nem pesquisa | paginação de 20 em 20 e pesquisa por nome |
| Cada serviço abriria uma conexão própria com o banco | uma conexão compartilhada por requisição |

---

## Tecnologias e portas

| Parte | Tecnologia | Endereço |
| ----- | ---------- | -------- |
| Frontend | Apache (`httpd:2.4-alpine`) + HTML, CSS e JavaScript (ES Modules) | http://localhost:8080 |
| Backend (API) | Apache + PHP 8.3 (`php:8.3-apache`) | http://localhost:8081 |
| Banco de dados | SQLite com PDO (arquivo em volume Docker) | dentro do backend |

```
┌──────────────────────────┐        HTTP + JSON        ┌──────────────────────────┐
│  Navegador               │  fetch() + CORS           │  API PHP                 │
│  http://localhost:8080   │ ───────────────────────►  │  http://localhost:8081   │
│  index.html (pessoas)    │ ◄───────────────────────  │  Router → Controller →   │
│  medicos.html (médicos)  │        JSON / erros       │  Service → Repository    │
└──────────────────────────┘                           │  → PDO → SQLite          │
                                                       └──────────────────────────┘
```

---

## Como executar

Pré-requisito: **Docker** com Docker Compose.

```bash
docker compose up --build
```

Espere o backend ficar `healthy` e acesse **<http://localhost:8080>**.

> ⚠️ **Não abra o `index.html` com dois cliques na pasta.** Aberto como arquivo (`file://`),
> o navegador bloqueia o JavaScript da página: a lista, a pesquisa e o calendário não aparecem.
> Use sempre o endereço `http://localhost:8080`.

Para parar:

```bash
docker compose down        # mantém os dados
docker compose down -v     # apaga também o banco
```

### Como usar

1. Na **tela 1**, cadastre pessoas. Para testar, use CPFs válidos fictícios como
   `529.982.247-25`, `111.444.777-35` ou `123.456.789-09`. Um número inventado é recusado
   porque o sistema confere os dígitos verificadores.
2. Clique na **seta da direita** para ir à tela de médicos.
3. Cadastre um ou mais médicos, com CRM no formato `123456/SP`.
4. No **calendário**, clique em um dia, marque os médicos e clique em **Salvar**.

---

## Estrutura do projeto

Os arquivos marcados com ★ foram criados neste trabalho.

```
.
├── docker-compose.yml
├── ERROS_ENCONTRADOS.md            ★ erros do código original e como foram corrigidos
├── docs/                           ★ prints usados neste README
├── backend/
│   ├── database/schema.sql         # tabelas pessoas, medicos ★ e escala ★
│   ├── docker/entrypoint.sh        # inicializa o banco e sobe o Apache
│   ├── public/index.php            # ponto de entrada único da API
│   ├── tests/                      # testes sem PHPUnit
│   │   └── grupos/medicos.php      ★ testes de médicos e da escala
│   └── src/
│       ├── Bootstrap.php           # monta as dependências (uma conexão por requisição)
│       ├── Routes.php              # rotas de /pessoas, /medicos ★ e /escala ★
│       ├── Domain/
│       │   ├── RegrasDeCadastro.php ★ regras de nome, CPF e RG usadas pelos dois cadastros
│       │   ├── Crm.php             ★ valida e padroniza o CRM (123456/SP)
│       │   ├── Medico.php          ★
│       │   └── MedicoValidator.php ★
│       ├── Repository/             # SQL (PdoMedicoRepository ★, PdoEscalaRepository ★)
│       ├── Service/                # regras de negócio (MedicoService ★, EscalaService ★)
│       ├── Controller/             # HTTP → serviço (MedicoController ★, EscalaController ★)
│       └── Http/                   # Router, Request, Response, CORS, erros
└── frontend/
    ├── tests/grupos/lista.js       ★ testes de pesquisa, paginação, calendário e CRM
    └── public/
        ├── index.html              # tela 1: pessoas
        ├── medicos.html            ★ tela 2: médicos + escala
        ├── css/style.css
        └── js/
            ├── app.js              # inicia a tela 1
            ├── medicos.js          ★ inicia a tela 2
            ├── api.js              # cliente da API (pessoas, médicos ★, escala ★)
            ├── validador.js        # validação no navegador (pessoa e médico ★)
            ├── lista.js            ★ pesquisa por nome e paginação
            ├── calendario.js       ★ cálculo dos dias de cada mês
            ├── paginas/cadastro.js ★ controle de uma tela de cadastro (serve para as duas)
            └── ui/
                ├── formulario.js   # campos e mensagens de erro
                ├── tabela.js       # tabela + paginação
                ├── calendario.js   ★ desenho do calendário e janela de escolha
                └── mensagens.js    # avisos de sucesso/erro
```

O cadastro de médicos **reaproveita** o código do cadastro de pessoas em vez de copiá-lo. O
`paginas/cadastro.js` controla qualquer tela de cadastro, e cada tela informa só os seus campos,
colunas e textos. No backend, as regras de nome e CPF ficam em `RegrasDeCadastro.php`, então as
duas telas mostram exatamente as mesmas mensagens.

---

## API

Base: `http://localhost:8081`

| Método | Rota | O que faz | Sucesso |
| ------ | ---- | --------- | ------- |
| `GET` | `/health` | verifica se a API está no ar | `200` |
| `GET` | `/pessoas` | lista as pessoas | `200` |
| `GET` | `/pessoas/{id}` | busca uma pessoa | `200` |
| `POST` | `/pessoas` | cadastra uma pessoa | `201` |
| `PUT` | `/pessoas/{id}` | atualiza uma pessoa | `200` |
| `DELETE` | `/pessoas/{id}` | exclui uma pessoa | `204` |
| `GET` | `/medicos` | lista os médicos | `200` |
| `GET` | `/medicos/{id}` | busca um médico | `200` |
| `POST` | `/medicos` | cadastra um médico | `201` |
| `PUT` | `/medicos/{id}` | atualiza um médico | `200` |
| `DELETE` | `/medicos/{id}` | exclui um médico (e o tira da escala) | `204` |
| `GET` | `/escala/{ano}` | escala do ano: `{"2026-12-11": [1, 2]}` | `200` |
| `PUT` | `/escala/{AAAA-MM-DD}` | define os médicos do dia: `{"medico_ids": [1, 2]}` | `200` |

Exemplos:

```bash
curl -X POST http://localhost:8081/medicos \
  -H 'Content-Type: application/json' \
  -d '{"nome":"Carlos Pereira","cpf":"529.982.247-25","crm":"123456/SP","nome_genitora":"Helena Pereira"}'

curl -X PUT http://localhost:8081/escala/2026-12-11 \
  -H 'Content-Type: application/json' \
  -d '{"medico_ids":[1]}'

curl http://localhost:8081/escala/2026
```

Os erros vêm sempre no mesmo formato, com a mensagem de cada campo. O frontend usa essas mensagens
para destacar o campo certo:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Existem campos inválidos na requisição.",
    "fields": { "crm": "Informe o CRM no formato 123456/UF." }
  }
}
```

---

## Regras de validação

| Campo | Regra |
| ----- | ----- |
| Nome completo `*` | obrigatório, de 3 a 120 caracteres, só letras (com acento), espaço, `'`, `.` e `-` |
| CPF `*` | obrigatório, 11 dígitos com dígitos verificadores válidos, sem repetir no cadastro |
| RG | **opcional**; se preenchido, de 4 a 20 caracteres |
| CRM `*` (médicos) | obrigatório, de 4 a 7 dígitos + UF válida, sem repetir; aceita `123456/SP`, `123456-sp` ou `SP 123456` |
| Nome da genitora `*` | mesmas regras do nome |
| Dia da escala | data real (31/02 é recusado) e só médicos cadastrados |

A validação existe **nos dois lados**: no navegador, para avisar o usuário na hora, e na API, que
é quem decide de verdade (qualquer pessoa pode chamar a API sem passar pela tela).

---

## Banco de dados

SQLite, acessado só por **PDO com prepared statements** (protege contra SQL injection). As tabelas
são criadas automaticamente quando o container sobe, inclusive num banco que já tem dados.

| Tabela | Colunas principais |
| ------ | ------------------ |
| `pessoas` | `id`, `nome`, `cpf` (único), `rg`, `nome_genitora` |
| `medicos` | `id`, `nome`, `cpf` (único), `crm` (único), `nome_genitora` |
| `escala` | `data`, `medico_id` → `medicos.id` com `ON DELETE CASCADE` |

---

## Testes

```bash
docker compose --profile testes run --rm unidade           # 125 casos (backend, sem rede)
docker compose --profile testes run --rm testes            # 54 casos (API no ar)
docker compose --profile testes run --rm frontend-testes   # 72 casos (JavaScript)
./scripts/smoke-test.sh                                    # teste rápido com curl
```

Ou direto na máquina, se tiver `php` e `node`:

```bash
php backend/tests/unidade.php
APP_URL=http://localhost:8081 php backend/tests/rodar.php
cd frontend && node tests/rodar.js
```

Os testes novos cobrem: CRM obrigatório, único e padronizado, data inválida na escala, médico
inexistente na escala, exclusão de médico limpando a escala, pesquisa sem acento, paginação de
20 em 20 e o cálculo dos dias de cada mês (incluindo ano bissexto).

---

## Solução de problemas

| Problema | Solução |
| -------- | ------- |
| Calendário e lista não aparecem | a página foi aberta pela pasta; acesse http://localhost:8080 |
| "O CPF informado é inválido." | o número precisa ser um CPF válido; use um dos CPFs de teste acima |
| "Não foi possível conectar ao servidor" | o backend está parado; confira com `docker compose ps` |
| As alterações não aparecem | rode de novo com `docker compose up --build` |
| Quero começar com o banco vazio | `docker compose down -v && docker compose up --build` |

---

> Projeto acadêmico: use apenas dados fictícios. Não há login nem HTTPS, então não é para usar
> em produção.
