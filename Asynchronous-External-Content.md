## Asynchronous External Content

##### Create placeholder in the view

```bash
nano app/views/layouts/application.html.erb
```

```erb
...
    <div id="navbar">
      <ul class="nav navbar-nav">
        <%= link_to('Rails Apz', '/', class: 'navbar-brand') %>
        <li><%= link_to('Articles', articles_path) %></li>
        <li><%= link_to('Authors', authors_path) %></li>
      </ul>
      <ul class="nav navbar-nav navbar-right">
        <p id="weather" class="navbar-text">Loading weather...</p>
      </ul>
    </div>
...
```

##### Add data using JS

```bash
nano app/assets/javascripts/application.js
```

```js
...
ready = function() {
  ...
  weather();
}
$(document).ready(ready);
$(document).on('page:load', ready);
function weather() {
  url = 'http://api.openweathermap.org/data/2.5/weather?q=Sao_Paulo,br&units=metric'
  $.getJSON(url, function(data) {
    $('#weather').html('Sao Paulo: ' + data.main.temp + ' Celsius');
  });
}
```

Utilizamos AJAX (getJSON) devido sua capacidade de carregar o conteúdo de forma assíncrona. Assim, a página não fica esperando uma requisição externa para ser carregada. Afinal, não podemos garantir que o servidor externo responderá, nem o tempo que irá demorar para completar essa ação.

##### Open any page in the browser and check for weather info

```bash
open http://localhost:3000
```

##### Add asynchronous external content to Git

```bash
git add .
git commit -m "Add asynchronous external content"
```

##### Next step: [Cached External Content](https://github.com/jp7internet/rails-apz/wiki/Cached-External-Content)
