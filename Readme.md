# 🐦 TwiDIO — TDD com Node.js e TypeScript

Projeto do desafio **"Explorando o TDD na prática com TypeScript"** do bootcamp da [DIO](https://www.dio.me/).

> Fork do projeto original de [nathsouzadev](https://github.com/nathsouzadev/twidio) (branch `savePost`), com **correção de bug nos testes de integração** — a suíte agora passa 100%.

## ✅ Resultado dos testes

Test Suites: 7 passed, 7 total
Tests:       11 passed, 11 total


- **Testes unitários** (`src/`) — controllers, services e repository, com mocks
- **Teste de integração** (`tests/`) — requisição HTTP real à API com o servidor no ar

## 🐛 Bug corrigido (troubleshooting)

O teste de integração `tests/posts.test.ts` falhava com `AggregateError` / `ECONNRESET`. Investigação:

1. O servidor subia, mas toda requisição morria com `EntityMetadataNotFoundError: No metadata for "Post" was found`
2. Causa raiz no `ormconfig.js`: a comparação `process.env.PORT === 5001` **compara string com número** — variáveis de ambiente são sempre strings, então `"5001" === 5001` é sempre `false`
3. Com isso, o TypeORM buscava as entidades em `build/entities/*.js` (inexistente sem build) em vez de `src/entities/*.ts`

**Correção:** comparar com string — `process.env.PORT === '5001'` — nas três ocorrências do `ormconfig.js`.

Bônus de compatibilidade: o script `dev` usa `export PORT=5001` (sintaxe Linux/Mac). No Windows/PowerShell, rodar:

```powershell
$env:PORT=5001; npx ts-node-dev src/index.ts
```

## 🛠️ Tecnologias

- Node.js · TypeScript · Express
- **Jest + ts-jest** — testes unitários (TDD)
- **Supertest** — testes de integração da API
- TypeORM + SQLite — persistência
- ESLint · Swagger

## ▶️ Como executar

```bash
git clone https://github.com/IdnaReis/twidio.git
cd twidio
git checkout savePost
npm install
```

**Testes unitários** (não precisam de servidor):

```bash
npm run test:unit
```

**Testes de integração** (requerem a aplicação no ar):

```bash
# Terminal 1 — subir o servidor (Windows/PowerShell):
$env:PORT=5001; npx ts-node-dev src/index.ts

# Terminal 2:
npm run test:integration
```

**Suíte completa:** `npm test`

## 📚 O que pratiquei

- Princípios de TDD com TypeScript
- Diferença prática entre testes unitários (mocks) e de integração (ambiente real)
- Diagnóstico sistemático: leitura de stack trace, isolamento de testes, análise de configuração
- Git avançado: fork, upstream, fetch e checkout de branch remota

## 👩‍💻 Autora da correção

**Idna Reis** — QA com 18 anos de experiência em validação de sistemas, em transição para automação de testes.
[GitHub](https://github.com/IdnaReis)
