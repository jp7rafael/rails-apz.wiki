## Bootstrap

Bootstrap é framework para desenvolvimento front-end responsivo.

##### Add Bootstrap gem, generate SimpleForm for Bootstrap and restart server

```bash
echo "gem 'bootstrap-sass', '~> 3.3.5'" >> Gemfile
bundle install
rails g simple_form:install --bootstrap
rails s
```

Bootstrap SASS é uma biblioteca que gerencia o boostrap no Asset pipeline do Rails.

Asset pipeline é uma maneira de compilar os assets. Ele faz a minificação e compressão dos arquivos.

Minificação é uma técnica que remove todos os caracteres não necessários, como espaços em branco, novas linhas, comentários, etc. Ele faz com que os arquivos possuam um tamanho menor, porém deixa mais difícil a depuração do código.

##### Add Bootstrap Sprokets to JS, remove application.css and create application.scss

```bash
echo "//= require bootstrap-sprockets" >> app/assets/javascripts/application.js
rm app/assets/stylesheets/application.css
```
Sprockets é a maneira que o Rails compila e serve os Assest.

Estamos adicionando o JavaScript do Boostrap na aplicação e removemos o arquivo "application.css" porque utilizaremos o SASS.

```bash
nano app/assets/stylesheets/application.scss
```

```scss
@import "bootstrap-sprockets";
@import "bootstrap";
```

Adicionamos os estilos do Boostrap na aplicação.

##### Add basic HTML to layout

```bash
nano app/views/layouts/application.html.erb
```

```erb
<nav class="navbar navbar-inverse">
  <div class="container">
    <div id="navbar">
      <ul class="nav navbar-nav">
        <%= link_to('Rails Apz', '/', class: 'navbar-brand') %>
        <li><%= link_to('Articles', articles_path) %></li>
        <li><%= link_to('Authors', authors_path) %></li>
      </ul>
    </div>
  </div>
</nav>
<div class="container">
  <%= yield %>
</div>
```

Aqui adicionamos as classes do Bootstrap que acrescentam o estilo e mudam o visual dos elementos HTML.

##### Generate welcome page

```bash
rails g controller Welcome index --no-helper --no-assets --no-test-framework
```

##### Set root route to welcome index

```bash
nano config/routes.rb
```

```ruby
Rails.application.routes.draw do
  root 'welcome#index'
```

Para nossa página de Welcome precisamos apenas da rota index.

##### Customize view

```bash
nano app/views/welcome/index.html.erb
```

```erb
<div class="jumbotron">
  <h1>Rails Apz</h1>
  <p>The guide to build a Rails app from a to z.</p>
  <p>
    <a class="btn btn-lg btn-primary" href="https://github.com/jp7internet/rails-apz" role="button">View On GitHub</a>
  </p>
</div>
```

##### Add Bootstrap classes in tables and buttons

```bash
nano app/views/articles/index.html.erb;nano app/views/authors/index.html.erb
```

```erb
<table class="table">
<%= link_to 'New Author', new_author_path, class: 'btn btn-primary' %>
<%= link_to 'New Article', new_article_path, class: 'btn btn-primary' %>
```

```bash
nano app/views/articles/_form.html.erb;nano app/views/authors/_form.html.erb
```

```erb
<%= f.button :submit, class: 'btn btn-primary' %>
```

##### Create partial to show flash messages

```bash
nano app/views/layouts/_flash.html.erb
```

```erb
<% flash.each do |name, msg| %>
  <%= content_tag :div, msg, class: "alert alert-#{name == 'notice' ? 'info' : name}" %>
<% end %>
```

##### Replace Rails default notice tag with flash from index and show views

```bash
nano app/views/articles/index.html.erb; \
nano app/views/articles/show.html.erb;  \
nano app/views/authors/index.html.erb;  \
nano app/views/authors/show.html.erb
```

```erb
<%= render 'layouts/flash' %>
<!-- <p id="notice"><%= notice %></p> -->
```

##### Open forms in the browser to check the results

```bash
open http://localhost:3000/articles
```

```bash
open http://localhost:3000/articles/new
```

##### Add Bootstrap to Git

```bash
git add .
git commit -m "Add Bootstrap"
```

##### Next step: [Ajax CRUD](https://github.com/jp7internet/rails-apz/wiki/Ajax-CRUD)
