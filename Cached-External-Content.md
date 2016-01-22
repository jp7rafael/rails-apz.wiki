## Cached External Content

Cache é um armazenamento de dados em uma fonte diferente da original com objetivo de acelerar o processo de recuperação dos dados. 

Quando cacheamos os dados externos, podemos utilizá-los independentemente se o servidor externo esteja funcionando ou não.

##### Install Redis Gem

```bash
echo "gem 'redis-rails'" >> Gemfile
```

Utilizaremos o Redis para fazer o cache dos dados.

```bash
bundle install
```

##### Add Redis to config

```bash
nano config/application.rb
```

```bash
config.cache_store = :redis_store
```

##### Create weather model

```bash
nano app/models/weather.rb
```

```ruby
class Weather

  def self.read
    Rails.cache.read('weather')
  end
  def self.write
    require 'open-uri'
    json = open('http://api.openweathermap.org/data/2.5/weather?q=Sao_Paulo,br&units=metric').read
    hash = JSON.parse json
    hash['datetime'] = Time.now.to_i
    Rails.cache.write('weather', hash)
    hash
  end
  def self.fetch
    if read
      if age > 60
        WeatherUpdateJob.perform_later
      end
      read
    else
      write
    end
  end
  def self.age
    if read
      (Time.now - Time.at(read['datetime']).to_datetime) / 1.minute
    end
  end
end
```
Apenas atualizamos o cache quando quando mais de 60 minutos se passarem, para evitar uma quantidade muito grande de acesso ao servidor externo.

##### Create active job

```bash
rails g job weather_update
```

Um Active Job é uma interface para gerenciamento de Jobs em segundo plano.

```bash
nano app/jobs/weather_update_job.rb
```

```ruby
class WeatherUpdateJob < ActiveJob::Base
  queue_as :default
  def perform(*args)
    Weather.write
  end
end
```

##### Add routes and create controller

```bash
nano config/routes.rb
```

```ruby
...
  get 'weather'        => 'weather#show'
  get 'weather/update' => 'weather#update'
...
```

```bash
nano app/controllers/weather_controller.rb
```

```ruby
class WeatherController < ApplicationController
  def show
    render json: Weather.fetch
  end
  def update
    Weather.write
    redirect_to weather_url
  end
end
```

* Show: mostra os dados guardados no cache.
* Update: atualiza os dados de temperatura.

##### Replace JS with local URI and show when the data was cached

```bash
nano app/assets/javascripts/application.js
```

```js
function weather() {
  $.getJSON("/weather", function(data) {
    var datetime = new Date(data.datetime*1000);
    $('#weather').html('Sao Paulo: ' + data.main.temp + ' Celsius - Last update: ' + datetime.toString());
  });
}
```

Agora ao invés de requisitar os dados em um servidor externo, estamos requisitando em nosso próprio servidor.

Note que precisamos converter a data para milissegundos antes de criar um objeto Date.

##### Create task to be executed from time-to-time using cron

```bash
nano lib/tasks/weather.rake
```

```ruby
desc "This task is called using cron or Heroku scheduler add-on"
task :weather => :environment do
  Weather.write
  puts Weather.read
end
```

Cron é um agendador de tarefas que integra sistemas baseados em UNIX.

##### Restart Redis and Sidekiq with mailers and default

```bash
redis-server
```

```bash
sidekiq -q mailers -q default
```

##### Open Rails console and play with cache

```bash
spring stop
rails c
```

Spring é um aplicação que tem por objetivo reduzir o tempo de inicialização de uma aplicação Rails pré carregando seus componentes. Estamos parando esse serviço para evitar influência de algum tipo de cache por parte do mesmo.

```ruby
Weather.read
Weather.fetch
Weather.write
Weather.read
Weather.age
WeatherUpdateJob.perform_later
```

##### Restart Rails server

```bash
rails s
```

##### Open any page in the browser and check for weather info

```bash
open http://localhost:3000
```

##### Add cached external content to Git

```bash
git add .
git commit -m "Add cached external content"
```

##### Next step: [Tests](https://github.com/jp7internet/rails-apz/wiki/Tests)
