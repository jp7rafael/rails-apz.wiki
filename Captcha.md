## Captcha

Captcha é teste cognitivo para diferenciar um humano de um computador, utilizado como ferramenta anti-spam.

##### Install Rails Recaptcha Gem

```bash
echo "gem 'recaptcha', require: 'recaptcha/rails'" >> Gemfile
bundle install
```

Recaptcha é uma implementação do sistema de captcha.

##### Add initializer

```bash
nano config/initializers/recaptcha.rb
```

```ruby
Recaptcha.configure do |config|
  config.public_key  = ENV['RECAPTCHA_PUBLIC_KEY']
  config.private_key = ENV['RECAPTCHA_PRIVATE_KEY']
  config.api_version = 'v2'
end
```

Initializers são arquivos de configurações personalizados que são carregados automaticamente pelo framework.

##### Add tags and controller check

```bash
nano app/views/recommendations/_form.html.erb
```

```erb
<%= simple_form_for([@article, @recommendation]) do |f| %>
  <%= f.input :email %>
  <%= recaptcha_tags %>
  <%= f.button :submit, class: 'btn btn-primary' %>
<% end %>
```

```bash
nano app/controllers/recommendations_controller.rb
```

```ruby
...
if @recommendation.valid? && verify_recaptcha(model: @recomendation)...
        format.html { redirect_to articles_url, notice: 'Recommendation...' }
        format.json { render json: @recomendation }
else
...
```

Validação necessária para verificar se o captcha foi preenchido corretamente.

##### Restart Rails server

```bash
rails s
```

##### Send recommendation using the browser

```bash
open http://localhost:3000/articles/1/recommendations/new
```

##### Add Recaptcha to Git

```bash
git add .
git commit -m "Add recaptcha"
```

##### Next step: [Async External Content](https://github.com/jp7internet/rails-apz/wiki/Asynchronous-External-Content)
