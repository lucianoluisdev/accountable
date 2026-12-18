Este projeto usará a seguinte stack técnica de alto nível:

1. Node.js 26, o LTS atual (24 ou superior funciona) / TypeScript para o frontend, usando React e Vite, em `frontend/`
2. Python 3.12 para o backend usando uv, com FastAPI, em `backend/`, com `pyproject.toml` e `uv.lock` na raiz do repositório

O frontend obtém seus dados da API JSON do backend. O backend mantém os dados em um arquivo de banco de dados SQLite local, usando SQLAlchemy Core sem SQL bruto, e o preenche com os dados de exemplo quando o banco de dados é novo.

Prefira bibliotecas populares e bem mantidas em vez de código próprio, como para as tabelas de dados, os gráficos e o pipeline de arrastar e soltar. Não implemente na mão o que uma biblioteca madura faz bem.

Por enquanto ele roda localmente. Depois, o Supabase fornecerá autenticação e o banco de dados, e o aplicativo será implantado no Render.

Os comandos são scripts npm em um `package.json` na raiz do repositório, com `frontend/` como um workspace npm, para que funcionem igual no Mac, Linux e Windows:

- `npm run dev` inicia o backend e o frontend juntos
- `npm test` executa todos os testes e falha se algum teste falhar
- `npm run seed` redefine o banco de dados para os dados de exemplo

`docs/STATUS.md` diz como rodar o aplicativo. `README.md` é o próprio guia do curso, então deixe-o como está.

Os testes cobrirão:

1. Testes unitários para o frontend, usando Vitest
2. Testes unitários para o backend, usando pytest
3. Testes ponta a ponta do aplicativo inteiro em um navegador, em `e2e/`, usando Playwright Test (`@playwright/test`) com o Google Chrome instalado. Eles iniciam o aplicativo por conta própria, então `npm test` não precisa de nada mais rodando.

Os testes usam um banco de dados próprio, então executá-los nunca altera os seus dados.