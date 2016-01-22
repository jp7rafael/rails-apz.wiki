## Associations

##### Generate basic CRUD for authors

```bash
rails g scaffold Author name:string email:string --no-helper --no-assets
```

##### Generate association between articles and authors

```bash
rails g migration AddAuthorToArticles author:references
```

Essa migração tem por objetivo relacionar os Artigos com os Autores, por meio dela já são geradas as chaves estrangeiras que concretizam o relacionamento no banco de dados.

```bash
nano app/models/article.rb
```

```ruby
class Article < ActiveRecord::Base
  belongs_to :author
  ..
```

Também precisamos adicionar as relações a nível de modelo, assim o framework se encarregará de criar os métodos que facilitam encontrar os Artigos e Autores relacionados.

```bash
nano app/models/author.rb
```

```bash
class Author < ActiveRecord::Base
  has_many :articles
  ...
```

```bash
rake db:migrate
```

##### Add author_id to trusted parameters

```bash
nano app/controllers/articles_controller.rb
```

```ruby
...
    def article_params
      params.require(:article).permit(:title, :content, :author_id)
    end
...
```

Aqui estamos permitindo que além do título e do conteúdo, a identificação do autor também possa ser atribuída pela interface. Se não o colocássemos como permitido, esses campos só poderia ser alterado a nível de modelo.

##### Create author using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/authors \
     --data "author[name]=Author Name" \
     --data "author[email]=author@domain.local"
```

##### Open author in the browser and check if the new record was created

```bash
open http://localhost:3000/authors
```

##### Associate author to existing article using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/articles/1.json \
     --data "_method=patch" \
     --data "article[author_id]=1"
```

##### Add author to articles views HTML

```bash
nano app/views/articles/index.html.erb
```

```erb
...
      <th>Title</th>
      <th>Content</th>
      <th>Author</th>
...
        <td><%= article.title %></td>
        <td><%= article.content %></td>
        <td><%= article.author.name if article.author %></td>
...
```

```bash
nano app/views/articles/_form.html.erb
```

```erb
...
  <div class="field">
    <%= f.label :author %><br>
    <%= f.collection_select(:author_id, Author.all, :id, :name, prompt: 'Select Author') %>
  </div>
...
```

```bash
nano app/views/articles/show.html.erb
```

```erb
...
<p>
  <strong>Author:</strong>
  <%= @article.author.name if @article.author %>
</p>
...
```

##### Add author to articles views JSON

```bash
nano app/views/articles/index.json.jbuilder
```

Jbuilder é o arquivo no qual se pode definir como será o retorno das requisições JSON.

```ruby
json.extract! article, :id, :title, :content, :author
```

```bash
nano app/views/articles/show.json.jbuilder
```

```ruby
json.extract! @article, :id, :title, :content, :author, :created_at, :updated_at
```

##### Open articles in the browser and check if there are records with authors

```bash
open http://localhost:3000/articles
```

##### Add authors and associations to Git

```bash
git add .
git commit -m "Add authors and associations"
```

##### Next step: [SimpleForm](https://github.com/jp7internet/rails-apz/wiki/SimpleForm)
