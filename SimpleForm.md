## SimpleForm

##### Add SimpleForm gem and restart server

```bash
echo "gem 'simple_form'" >> Gemfile
bundle install
rails s
```
Bundle é um gerenciador de dependências ruby. Quando o comando "bulde install" é executado ele instala os pacotes presentes no Gemfile, respeitando as versões especificadas. Quando nenhuma versão é informada ele utiliza a útima versão.

SimpleForm é uma biblioteca que facilita a criação de formulários.

##### Simplify authors form

```bash
nano app/views/authors/_form.html.erb
```

```erb
<%= simple_form_for(@author) do |f| %>
  <%= f.input :name %>
  <%= f.input :email %>
  <%= f.button :submit %>
<% end %>
```

Com o SimpleForm precisamos escrever bem menos código para construir o formulário. Ele automaticamente irá gerar os labels e os inputs para cada campo.

##### Simplify articles form

```bash
nano app/views/articles/_form.html.erb
```

```erb
<%= simple_form_for(@article) do |f| %>
  <%= f.input :title %>
  <%= f.input :content %>
  <%= f.association :author %>
  <%= f.button :submit %>
<% end %>
```

##### Open forms in the browser to check

```bash
open http://localhost:3000/articles/new
```

```bash
open http://localhost:3000/authors/new
```

##### Add SimpleForm to Git

```bash
git add .
git commit -m "Add SimpleForm"
```

##### Next step: [Bootstrap](https://github.com/jp7internet/rails-apz/wiki/Bootstrap)
