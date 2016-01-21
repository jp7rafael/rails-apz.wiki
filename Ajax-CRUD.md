## Ajax CRUD

##### Add event listeners to elements with data-remote and "btn" CSS class

```bash
nano app/assets/javascripts/application.js
```

```js
...
// Add Ajax CRUD
var ready;
ready = function() {
  var container, modal;
  modal = $("#modal");
  container = $("#container");
  container.on("ajax:success", ".btn[data-remote=true]", function(e, data, status, xhr) {
    modal.find(".modal-body").html(xhr.responseText);
    modal.modal('show');
  }).on("ajax:error", function(e, xhr, status, error) {
    container.append("<p>ERROR</p>");
  });
  modal.on("ajax:success", "form", function(e, data, status, xhr) {
    if (xhr.responseText.indexOf('was successfully created') !== -1) {
      container.html(xhr.responseText);
      modal.modal('hide');
    } else {
      modal.find(".modal-body").html(xhr.responseText);
    }
  }).on("ajax:error", function(e, xhr, status, error) {
    modal.append("<p>ERROR</p>");
  });
}
$(document).ready(ready);
$(document).on('page:load', ready);
```

Aqui estamos fazendo com que as respostas às requisições utilizando "data-remote" sejam inseridas dentro da modal.

Também escondemos a modal quando a requisição de um formulário obteve código de sucesso, ou exibimos os erros quando há erros.

Modal é um modelo HTML de um dialogo popup que adicionaremos abaixo.

##### Change application controller to not render layout for XHR requests

```bash
nano app/controllers/application_controller.rb
```

```ruby
  ...
  skip_before_action :verify_authenticity_token, if: :json_request?
  layout proc { false if request.xhr? }
  ...
```

Aqui manteremos o template HTML como padrão, mas o desabilitaremos se for uma requisição AJAX.

AJAX é uma maneira de enviar requisições assincronas utilizando o JavaScript. Removendo, assim, a necessidade de recarregar a página para completar a operação.

##### Change articles controller save to redirect to index after success

```bash
nano app/controllers/articles_controller.rb
```

```ruby
...
      if @article.save
        format.html { redirect_to articles_url, notice: 'Article was successfully created.' }
...
```

##### Add id to container DIV and basic Bootstrap modal in the layout

```bash
nano app/views/layouts/application.html.erb
```

```erb
...
<div id="container" class="container">
  <%= yield %>
</div>
<div class="modal" id="modal">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-body"></div>
    </div>
  </div>
</div>
...
```

##### Add data-remote to create articles button and in the articles form

```bash
nano app/views/articles/index.html.erb
```

```erb
<%= link_to 'New Article Using Ajax', new_article_path, class: 'btn btn-primary', remote: true %>
```

data-remote é a estrutura que ativa o funcionamento JavaScript não intrusivo. Com está variável marcada com "true", o JQuery UJS irá automáticamente enviar as requisições utilizando AJAX.

JQuery UJS é a biblioteca do Rails que implementa o JavaScript não intrusivo. Tem como objetivo separar o JavaScript da estrutura front end.

```bash
nano app/views/articles/_form.html.erb
```

```erb
<%= simple_form_for(@article, remote: request.xhr?) do |f| %>
```

Estamos marcando como remote quando a requisição que carregou o formulário também for via AJAX.

##### Open articles in the browser and create a new article to validate

```bash
open http://localhost:3000/articles
```

##### Add Ajax CRUD to Git

```bash
git add .
git commit -m "Add ajax CRUD to insert articles"
```

##### Next step: [Send Email](https://github.com/jp7internet/rails-apz/wiki/Send-Email)
