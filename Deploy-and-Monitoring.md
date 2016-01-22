## Deploy and Monitoring

Deploy são todas as atividades necessárias para tornar sua aplicação disponível para uso em um servidor de aplicações. Para realizar essa tarefa utilizaremos o Heroku (uma plataforma de automatização de deploy).

##### Change database to Postgres replacing sqlite3 with pg

```bash
nano Gemfile
```

```ruby
# Use Postgres as the database for Active Record
gem 'pg'
```

O Heroku não tem suporte ao banco de dados SQLite, pois ele não possui um sistema de dados persistente. A cada novo deploy para o Heroku, uma nova máquina é alocada para rodar a aplicação, e todos os dados são descartados. Por isso, utilizaremos o Postgres como banco de dados.

```bash
bundle install
```

##### Update database config

```bash
nano config/database.yml
```

```yml
default: &default
  adapter: postgresql
  pool: 5
  timeout: 5000
development:
  <<: *default
  database: rails_apz_dev
test:
  <<: *default
  database: rails_apz_test
production:
  <<: *default
  database: rails_apz_prod  
```

##### Setup database

```bash
rake db:create
rake db:migrate
```

##### Restart Rails server and open any page to check your app

```bash
rails s
```

```bash
open http://localhost:3000
```

##### Create Heroku App

```bash
heroku create
```

O Heroku possui uma toolbelt que facilita a manipulação do app no servidor.

##### Get host name

```bash
export HOST_NAME_HEROKU=`heroku info -s | grep domain_name | cut -d= -f2`
```

##### Add host name to Recaptcha domains

```bash
open https://www.google.com/recaptcha/admin#list
```

##### Set ENV variables to Heroku

```bash
heroku config:set \
       HOST_NAME=$HOST_NAME_HEROKU \
       SMTP_HOST=$SMTP_HOST \
       SMTP_PORT=$SMTP_PORT \
       SMTP_USER=$SMTP_USER \
       SMTP_PASS=$SMTP_PASS \
       RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY \
       RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY
```

##### Create database and Redis

```bash
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
```
Heroku addons são serviços que possuem uma integração com o servidor do Heroku. 

Utilizaremos o heroku-postgresql como nosso banco de dados e heroku-redis como nosso servidor redis.

##### Install Unicorn as the app server and add rails_12factor

```bash
nano Gemfile
```

```ruby
# Use Unicorn as the app server
gem 'unicorn'
gem 'rails_12factor'
bundle install
```

Unicorn é um servidor HTTP que possui uma maior eficiência em relação ao servidor padrão do Rails. Ele aproveita os recursos do kernel de sistema baseados em Unix para prover concorrência (execução simultânea de processos) a aplicação.

Por causa do Gemfile o Heroku automaticamente identifica que estamos utilizando Ruby on Rails.

##### Create Procfile for Unicorn and Sidekiq

```bash
nano Procfile
```

```bash
web: bundle exec unicorn -p $PORT -c ./config/unicorn.rb
worker: bundle exec sidekiq -q mailers -q default
```

Procfile é um arquivo de especificação do que precisa ser executado para sua aplicação. Cada comando é executado em um dyno (um servidor) diferente.

##### Create Unicorn config

```bash
nano config/unicorn.rb
```

```ruby
worker_processes Integer(ENV["WEB_CONCURRENCY"] || 3)
timeout 90
preload_app true

before_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn master intercepting TERM and sending myself QUIT instead'
    Process.kill 'QUIT', Process.pid
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.connection.disconnect!
end

after_fork do |server, worker|
  Signal.trap 'TERM' do
    puts 'Unicorn worker intercepting TERM and doing nothing. Wait for master to send QUIT'
  end

  defined?(ActiveRecord::Base) and
    ActiveRecord::Base.establish_connection
end
```

Aqui configuramos como queremos que o Unicorn lide com os processos para nossa aplicação. 
Para nossa aplicação essa configuração é válida. 
[Mais detalhes de configuração](http://unicorn.bogomips.org/Unicorn/Configurator.html).

##### Add Heroku to Git

```bash
git add .
git commit -m "Add Heroku config"
git push
```

##### Push to Heroku and migrate

```bash
git push heroku master
heroku run rake db:migrate
```

Cada push para o Heroku será o deploy de uma nova versão da aplicação.

Como o banco de dados está vazio precisamos rodar as migrações.

##### Start worker dyno

```bash
heroku ps:scale worker=1
```

O Web é iniciado por padrão, mas o worker temos que iniciar manualmente. Podemos iniciar varias instâncias tanto para o servidor web, quanto para o worker.

##### Open the app

```bash
heroku open
```

##### Add Papertrail

```bash
heroku addons:create papertrail
heroku restart
```

```bash
heroku addons:open papertrail
```

Papertrail é uma plataforma que facilita a visualização dos logs da aplicação.

##### Next step: [Update README](https://github.com/jp7internet/rails-apz/wiki/Update-README)
