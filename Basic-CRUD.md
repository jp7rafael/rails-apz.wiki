## Basic CRUD

##### Generate basic CRUD for articles

```bash
rails g scaffold Article title:string content:text --no-helper --no-assets
```

Através do comando scaffold estamos gerando uma rota, modelo, migração do modelo, controller e riews. Sendo que:
* Modelo: entidade que representa os dados e as regras de negócio.
* Migração: arquivo que ajuda no controle de versão da estrutura do banco de dados.
* Controller: responsável pela comunicação com o model e a view.
* Views: controla a representação visual da informação.
* Rota: são um mapeamento entre a URL e o método do controller.

Aqui todo o código responsável por inserir, alterar e excluir um artigo é gerado. Nesse código já estão implementados os métodos do controller e as views [REST] (https://pt.wikipedia.org/wiki/REST):
* Index - Exibe todos artigos.
* Store - Cria uma artigo.
* Show - Exibe um artigo.
* Update - Atualiza um artigo.
* Destroy - Remove um artigo.

Os parâmetros "no-helper" e "no-assets" excluem a geração helper e assets. Sendo:
* Helpers: funções auxiliares a serem utlizadas pela view.
* Assets: CoffeeScript (é uma liguagem que adiciona elementes ao JavaScript) e SASS (extensão que adiciona recursos ao CSS).

Não os utilizaremos.

##### Run migration

```bash
rake db:migrate
```

Efetiva as mudanças estruturais do banco de dados.

Por padrão uma nova aplicação Rails é iniciada com o banco de dados SQLite. Ele é um banco de dados que grava as informações em um arquivo, então não é preciso configurá-lo.

##### Access articles in the browser

```bash
open http://localhost:3000/articles
```

##### Remove token from json requests to allow cURL

```bash
nano app/controllers/application_controller.rb
```

```ruby
class ApplicationController < ActionController::Base
  # Prevent CSRF attacks by raising an exception.
  # For APIs, you may want to use :null_session instead.
  protect_from_forgery with: :exception
  skip_before_action :verify_authenticity_token, if: :json_request?
  protected
  def json_request?
    request.format.json?
  end
end
```

CSRF Token é uma técnica utilizada para garantir que autenticidade da requisição, e assim evitar ataques [CSRF] (https://en.wikipedia.org/wiki/Cross-site_request_forgery). Para facilitar o processo não utilizaremos o token em requisições JSON.

before_action é um filtro que roda antes de uma ação (método) do controller. Também existem filtros que rodam depois (after_action) e no lugar (around_action). No caso estamos usando um skip_before_action que faz com que o filtro verify_authenticity_token não seja executado quando um JSON for requisitado.

##### Create article using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/articles \
     --data "article[title]=My Article" \
     --data "article[content]=My Article Content"
```

cURL é uma ferramenta que permite fazer requisições a partir do console.

##### Open articles in the browser and check if the new record was created

```bash
open http://localhost:3000/articles
```

##### Add basic validations

```bash
nano app/models/article.rb
```

```ruby
class Article < ActiveRecord::Base
  validates :title, presence: true, length: {
    minimum: 10,
    maximum: 100,
  }
  validates :content, presence: true, length: {
    minimum: 10,
    maximum: 1000,
  }
end
```

Em nosso modelo definimos as regras de validação dentre várias lógicas [pré-definidas] (http://guides.rubyonrails.org/active_record_validations.html). Quando houver uma tentativa de salvar o modelo que não respeite as validações, ocorrerá um erro e o objeto não será salvo no banco de dados.

Validações são úteis para garantir que os dados salvos são válidos para sua aplicação.

##### Update default tests fixtures

```bash
nano test/fixtures/articles.yml
```

```yml
one:
  title: My title has more than 10 characters
  content: My text has more than 10 characters
```

Fixtures são [YAMLs] (https://pt.wikipedia.org/wiki/YAML) que organizam os dados com objetivo de popular o banco de dados mais facilmente.

##### Test basic validations using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/articles \
     --data "article[title]=A" \
     --data "article[content]=B"
```

```bash
{"title":["is too short (minimum is 10 characters)"]}...
```

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/articles \
     --data "article[title]=Article Title" \
     --data "article[content]=Article Content"
```

```bash
{"id":2,"title":"Article Title","content":"Article Content"...
```

##### Add articles to Git

```bash
git add .
git commit -m "Add articles CRUD files"
```

Adicione uma nova versão para a aplicação.

##### Next step: [Associations](https://github.com/jp7internet/rails-apz/wiki/Associations)
