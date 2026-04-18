# Plano de Implementacao - Gerenciador de JSONs

## Objetivo
Criar um site estatico (HTML/JS/CSS) separado para gerenciar os arquivos JSON do repositorio BlazorTupaApi. O site deve permitir login protegido, edicao por formulario e edicao livre do JSON com validacao antes de salvar. As mudancas devem ser salvas via GitHub API e o deploy deve ser acionado manualmente via GitHub Actions.

## Escopo de arquivos JSON
- amigos.json
- calendario.json
- config.json
- orixas.json
- pontos.json
- preces.json

## Plano de Implementacao

1) Estrutura base do site estatico
- Criar pasta do projeto (ex: json-manager/)
- Arquivos: index.html, assets/css/style.css, assets/js/main.js, assets/js/github-api.js
- Bibliotecas: Bootstrap 5, JSONata (manipulacao de JSON), Octokit.js (GitHub API)

2) Autenticacao
- Pagina de login (login.html)
- Login simples via token GitHub pessoal
- Armazenar token em localStorage com aviso de seguranca
- Proteger rotas e funcoes com validacao do token

3) Carregamento dos JSONs
- Formulario para owner, repo, path (BlazorTupaApi/wwwroot/sample-data/)
- Listar arquivos JSON via GitHub API
- Carregar JSON selecionado via GitHub API

4) Formularios dinamicos
- Inferir schema do JSON (string, number, boolean, date, array, object)
- Gerar campos dinamicamente
- Arrays: adicionar, editar e remover itens
- Objetos aninhados: edicao hierarquica

5) Editor JSON livre
- Abas: Formulario e JSON Livre
- Editor com syntax highlighting (Monaco ou CodeMirror)
- Validar JSON antes de salvar (parse e mensagens de erro)

6) Upload para GitHub
- Usar GitHub API REST v3 para criar/atualizar arquivo
- Endpoint: PUT /repos/{owner}/{repo}/contents/{path}
- Configurar branch e mensagem de commit
- Detectar se arquivo existe (create vs update)

7) Deploy manual via GitHub Actions
- Criar workflow .github/workflows/deploy.yml se nao existir
- Botao "Disparar Deploy" que chama workflow_dispatch via API
- Requer permissao actions:read no token

8) Interface do gerenciador
- Sidebar com lista de JSONs
- Area central com abas e formulario
- Barra de acoes: Salvar, Descartar, Deploy
- Status visual de sucesso/erro

9) Tratamento de erros e validacao
- Validacao de JSON antes de enviar
- Mensagens claras para erros de API, rede e validacao
- Retry com backoff simples

10) Documentacao e seguranca
- README com setup do token e uso do sistema
- Avisos sobre localStorage e alternativas futuras (OAuth)

## Verificacao
- Login com token valido
- Listagem e carregamento dos JSONs
- Edicao por formulario e validacao
- Edicao livre com validacao
- Commit realizado no GitHub
- Deploy manual disparado e confirmado no Actions
