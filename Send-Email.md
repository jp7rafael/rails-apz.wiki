## Send Email

##### Generate mailer for articles

```bash
rails g mailer ArticleMailer
```

Mailers é uma estrutura do framework que permite enviar e-mails da nossa aplicação.

##### Add action to mailer

```bash
nano app/mailers/article_mailer.rb
```

```ruby
class ArticleMailer < ApplicationMailer
  def recommend(article, mail_to)
    @article = article
    mail(to: mail_to, subject: 'Article Recommendation')
  end
end
```

Assim como nos controllers, a view de recomendação por e-mail deve ter o mesmo nome do método.

##### Create the view

```bash
nano app/views/article_mailer/recommend.html.erb
```

```erb
<p>Dear friend,</p>
<p>Check this great article: <%= url_for @article %></p>
```

##### Add action to mailer preview

```bash
nano test/mailers/previews/article_mailer_preview.rb
```

```ruby
class ArticleMailerPreview < ActionMailer::Preview
  def recommend
    ArticleMailer.recommend(Article.first, 'debug@jp7.com.br')
  end
end
```

##### Change mailer config and restart the server

```bash
nano config/application.rb
```

```ruby
...
    config.action_mailer.default_url_options = { host: ENV['HOST_NAME'] }
    config.action_mailer.delivery_method = :smtp
    config.action_mailer.smtp_settings = {
      address:              ENV['SMTP_HOST'],
      port:                 ENV['SMTP_PORT'],
      domain:               ENV['HOST_NAME'],
      user_name:            ENV['SMTP_USER'],
      password:             ENV['SMTP_PASS'],
      authentication:       'plain',
      enable_starttls_auto: true
    }
...
```

Aqui trocamos a configuração de e-mail para obter a variáveis de acordo com o ambiente.

```bash
rails s
```

##### Check if the view is OK

```bash
open http://localhost:3000/rails/mailers/article_mailer/recommend
```

##### Change mailer config for development to raise errors

```bash
nano config/environments/development.rb
```

```ruby
...
  # Care if the mailer can't send.
  config.action_mailer.raise_delivery_errors = true
...
```

##### Open Rails console and send a message

```bash
rails c
```

Comando que inicia o terminal com o ambiente de sua aplicação.

```ruby
ArticleMailer.recommend(Article.first, 'jp@jp7.com.br').deliver_now
```

##### Add mailer to Git

```bash
git add .
git commit -m "Add mailer to recommend article"
```

##### Next step: [Jobs Queue](https://github.com/jp7internet/rails-apz/wiki/Jobs-Queue)
