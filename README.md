# Site pessoal com CodeIgniter 4

Projeto acadêmico. Site pessoal que fiz na disciplina de desenvolvimento web do curso de Análise e
Desenvolvimento de Sistemas da UNIVIÇOSA. Ele foi crescendo aula por aula: começou
com rotas e views, depois ganhou banco de dados, layout com menu, versão em inglês
e, por último, login e painel administrativo com o CodeIgniter Shield.

## O que o site tem

- Páginas de Início, Projetos, Certificações, Publicações, Blog, CV e Contato
- Versão em português e em inglês (`/pt/...` e `/en/...`), com botão para trocar
  o idioma em qualquer página
- Lateral com foto, descrição e links para as minhas redes, igual em todas as páginas
- Tema claro e escuro
- Login, cadastro e logout com o Shield
- Painel administrativo (só para quem está no grupo `admin`) para editar o texto
  das seções Projetos, Certificações, Publicações e Blog
- Tela de usuários no painel, com cadastro de novos usuários (precisa da permissão
  `users.create`)
- Endereços antigos (`/projetos`, `/blog`, `/cv`...) redirecionam para a versão em
  português, para nenhum link antigo quebrar

## Tecnologias

- PHP 8.2 ou mais novo
- CodeIgniter 4.7
- CodeIgniter Shield (autenticação, grupos e permissões)
- MySQL / MariaDB
- HTML, CSS e Font Awesome

## Como rodar no computador

1. Instale as dependências:

   ```
   composer install
   ```

2. Copie o arquivo `env` para `.env` e preencha a parte do banco:

   ```
   CI_ENVIRONMENT = development
   app.baseURL = 'http://localhost:8080/'

   database.default.hostname = localhost
   database.default.database = nome_do_banco
   database.default.username = root
   database.default.password =
   database.default.DBDriver = MySQLi
   ```

   O usuário e a senha do banco ficam só no `.env`, que não vai para o GitHub.
   No servidor da faculdade é preciso criar esse arquivo também.

3. Crie as tabelas (a tabela `Conteudo` e as tabelas do Shield):

   ```
   php spark migrate --all
   ```

4. Coloque os textos iniciais do site:

   ```
   php spark db:seed ConteudoInicial
   ```

5. Suba o servidor e abra http://localhost:8080:

   ```
   php spark serve
   ```

Para usar o painel, crie uma conta em `/register` e depois coloque essa conta no
grupo admin. O seeder `PromoverAdministrador` faz isso pelo e-mail que está
dentro dele (troque pelo e-mail da sua conta antes de rodar):

```
php spark db:seed PromoverAdministrador
```

## Banco de dados sem o spark

Se for usar o phpMyAdmin em vez das migrations, os scripts estão na pasta
`database/`:

| Arquivo | Para que serve |
|---------|----------------|
| `banco.sql` | cria a tabela `Conteudo` com os primeiros registros |
| `conteudos.sql` | coloca os textos de cada seção do site na tabela `Conteudo` |
| `shield.sql` | cria as tabelas do Shield (usuários, grupos, logins) |
| `a28305.sql` | cópia do banco que usei no servidor da faculdade |

## Rotas principais

| Endereço | O que abre | Precisa de login |
|----------|------------|------------------|
| `/` | redireciona para `/pt` | não |
| `/{pt ou en}` | página inicial | não |
| `/{pt ou en}/projetos`, `/certificacoes`, `/publicacoes`, `/blog`, `/cv`, `/contato` | páginas do site | não |
| `/login`, `/register` | login e cadastro (Shield) | não |
| `/conteudos`, `/conteudos/editar/{id}` | lista e edição dos conteúdos do banco | sim |
| `/admin` | painel administrativo | sim, grupo admin |
| `/admin/projetos`, `/admin/certificacoes`, `/admin/publicacoes`, `/admin/blog` | edição de cada seção | sim, grupo admin |
| `/admin/usuarios` | lista de usuários | sim, grupo admin |
| `POST /usuarios` | cadastro de usuário | sim, permissão `users.create` |

## Estrutura

```
app/
├── Config/Routes.php          rotas do site, do painel e do Shield
├── Controllers/
│   ├── ConteudoController.php páginas do site e edição de conteúdo
│   └── Admin/                 painel e usuários
├── Database/
│   ├── Migrations/            criação da tabela Conteudo
│   └── Seeds/                 textos iniciais e promoção para admin
├── Language/pt e en/          textos do site nos dois idiomas
├── Models/ConteudoModel.php   tabela Conteudo
└── Views/
    ├── layout/                layout do site (menu, lateral e rodapé) e do painel
    ├── admin/                 telas do painel
    └── conteudo/              listar e editar conteúdo
database/                      scripts SQL para o phpMyAdmin
public/                        index.php, CSS e imagens (é a pasta que o servidor deve abrir)
```

## Testes

```
composer test
```

São os testes de exemplo do CodeIgniter. Os dois que usam banco precisam da
extensão `sqlite3` do PHP ligada.

## Autora

Rhayane de Freitas Eloi, estudante de Análise e Desenvolvimento de Sistemas na
UNIVIÇOSA.

- GitHub: [devrhayaneads-maker](https://github.com/devrhayaneads-maker)
- LinkedIn: [Rhayane Freitas](https://www.linkedin.com/in/rhayane-freitas-95297a3a5/)

O projeto usa o CodeIgniter 4, que tem licença MIT (arquivo `LICENSE`).
