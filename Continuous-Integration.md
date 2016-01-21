## Continuous Integration

Travis é uma plataforma para automatização da execução dos testes.

##### Configure Travis

```bash
gem install travis
travis login --github-token YOUR_TOKEN
travis enable -r jp7internet/rails-apz
travis env set RECAPTCHA_PRIVATE_KEY $RECAPTCHA_PRIVATE_KEY -r jp7internet/rails-apz
travis env set RECAPTCHA_PUBLIC_KEY $RECAPTCHA_PUBLIC_KEY -r jp7internet/rails-apz
```

Aqui colocamos as configurações necessárias para o Travis acessar nosso código por meio do Github, ativar nossa aplicação e acessar nossa conta do Recaptcha.

##### Add travis config

```bash
nano .travis.yml
```

```yml
language: ruby
cache: bundler
rvm:
  - 2.1.5
script:
  - bundle exec rake db:test:prepare
  - bundle exec rake test test
```

Agora definimos para o Travis a Linguagem, o gerenciador de dependências, a versão do Ruby e os comandos necessários para rodar nossos tests.

##### Add Travis config to Git

```bash
git add .
git commit -m "Add Travis"
git push
```

##### Wait a moment and check if travis is started

```bash
travis whatsup
```

##### Config gem for code coverage

```
echo "gem 'codeclimate-test-reporter', group: :test, require: nil" >> Gemfile
bundle install
```
Code coverage é uma medida para especificar quantas (e também quais) linhas do código foram utilizadas durante o teste. O objetivo é mensurar quanto da implementação foi testado.

Estamos automatizando o code coverage utilizando o Code Climate.

##### Configure Code Climate

```bash
open https://codeclimate.com/github/signup
```

##### Add GitHub repository

![Add GitHub repository](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-add-github-repository.png)

##### Get code coverage key

![Get key for code coverage](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-code-coverage-key.png)

##### Add CODECLIMATE_REPO_TOKEN to env variables

```bash
export CODECLIMATE_REPO_TOKEN=XXXXXXXXXXXX
```

Identificação necessária do projeto para o Code Climate.

##### Add config to the very first line of test_spec

```bash
nano test/test_helper.rb
```

```ruby
require "codeclimate-test-reporter"
CodeClimate::TestReporter.start
...
```

Necessário para enviar os resultados code coverage para o Code Climate.

##### Run tests

```bash
rake test test
```

##### Check Result

![Code Climate Feed](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/codeclimate-feed.png)

##### Export Code Climate Key to Travis

```bash
travis env set CODECLIMATE_REPO_TOKEN $CODECLIMATE_REPO_TOKEN -r jp7internet/rails-apz
travis restart
```

Para integrar o code coverage do travis com o Code Climate.

##### Ignore coverage directory for commits

```bash
echo /coverage >> .gitignore
```

Não iremos controlar a versão de arquivos gerados.

##### Add continuous integration to Git

```bash
git add .
git commit -m "Add continuous integration with Travis and Code Climate"
git push
```

##### Wait a moment and check if travis is started

```bash
travis whatsup
```

##### Check the results and if code coverage report was sent

![Travis Send Coverage](https://raw.githubusercontent.com/wiki/jp7internet/rails-apz/images/travis-send-coverage.png)

##### Next step: [Deploy and Monitoring](https://github.com/jp7internet/rails-apz/wiki/Deploy-and-Monitoring)
