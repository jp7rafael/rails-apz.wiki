## Jobs Queue

Enviar e-mails diretamente na aplicação é uma tarefa que pode consumir um grande tempo, visto que depende de uma requisição externa para envio da menssagem. Por isso, uma boa prática é fazer com que está tarefa seja processada mais tarde em segundo plano.

Para isso salvamos nossa tarefa em uma fila de Jobs a serem realizados. Quando o job é completado ele é removido da fila. Caso ele falhe ele será reinserido na fila para uma nova tentaiva, quando atinge o número máximo de tentativas ele também é removido da fila.

##### Install Redis using Homebrew

```bash
brew install redis
```

Redis é um tipo de servidor para armazenamento de dados, que utiliza o modelo chave-valor para armazenamento dos dados. Aqui o utilizaremos para guardar a fila de jobs.

##### Install Sidekiq

```bash
nano Gemfile
```

```ruby
gem 'sidekiq'
gem 'sinatra', require: nil
```

Sidekiq é uma biblioteca para o gerenciamento dos jobs em segundo plano. 

```bash
bundle install
```

##### Set Sidekiq as default queue_adapter

```bash
nano config/application.rb
```

```ruby
...
    config.active_job.queue_adapter = :sidekiq
  end
end
```

##### Set Sidekiq web interface

```bash
nano config/routes.rb
```

```ruby
...
require 'sidekiq/web'
mount Sidekiq::Web => '/sidekiq'
...
```

O Sidekiq web é uma ferramenta de monitoramento do processamento dos Jobs com Sidekiq.

##### Ignore Redis dump.rdb for commits

```bash
echo dump.rdb >> .gitignore
```

Não colocaremos no controle de versão os dados, porque eles são dinâmicos.

##### Start Redis and Sidekiq for mailers

```bash
redis-server
```

```bash
sidekiq -q mailers
```

Commando responsável por processar o jobs dos mailers que estão na fila.

##### Restart Rails server

```bash
rails s
```

##### Open Rails console and send a message to queue (deliver_later)

```bash
rails c
```

```ruby
ArticleMailer.recommend(Article.first, 'jp@jp7.com.br').deliver_later
```

##### Open Sidekiq web interface and check if the job was processed

```bash
open http://localhost:3000/sidekiq
```

##### Add Sidekiq to Git

```bash
git add .
git commit -m "Add Sidekiq to send messages using queues"
```

##### Next step: [Email Controller and Views](https://github.com/jp7internet/rails-apz/wiki/Send-Email-Controller-and-Views)
