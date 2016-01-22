## Tests

##### Fix redirect after creating an article

```bash
nano test/controllers/articles_controller_test.rb
```

```ruby
...
  test "should create article" do
    assert_difference('Article.count') do
      post :create, article: { content: @article.content, title: @article.title }
    end

    assert_redirected_to articles_path
  end
...
```

Nós estamos redirecionando para index de Artigos ao invés do show. Então, devemos modificar isso nos testes também.

##### Run tests

```bash
rake test test
```

##### Check articles validations

```bash
nano test/controllers/articles_controller_test.rb
```

```ruby
...
  setup do
    @article = articles(:one)
    @article_2 = articles(:two)
  end
...
  test "should not create article with too short title" do
    assert_no_difference('Article.count') do
      post :create, article: { content: @article_2.content, title: @article_2.title }
    end

    assert_template :new
  end
...
```

##### Run tests

```bash
rake test test
```

Estamos rodando o comando test na pasta test. Poderíamos ter executado apenas um arquivo (passando o caminho), ou um teste específico (passando o caminho e a linha).

##### Add basic test for article recommendation

```bash
nano test/controllers/recommendations_controller_test.rb
```

```ruby
require 'test_helper'
class RecommendationsControllerTest < ActionController::TestCase
  include ActiveJob::TestHelper

  setup do
    @article = articles(:one)
    @recommendation = Recommendation.new({
      article: @article,
      email: 'user@domain.local'
    })
    @recommendation_2 = Recommendation.new({
      article: @article,
      email: 'invalid_email_address'
    })
  end

  test "should get new" do
    get :new, article_id: @article.id
    assert_response :success
  end
end
```

##### Run tests

```bash
rake test test
```

Sempre executamos todos os testes quando há alguma alteração no sistema para garantir que todas as outras partes funcionam corretamente.

##### Add additional tests for article recommendation

```bash
nano test/controllers/recommendations_controller_test.rb
```

```ruby
...
  test "should not create recommendation with invalid email" do
    assert_enqueued_jobs 0 do
      post :create, article_id: @article.id, recommendation: {
        email: @recommendation_2.email,
        title: @recommendation_2.article
      }
    end

    assert_template :new
  end

  test "should create recommendation" do
    assert_enqueued_jobs 1 do
      post :create, article_id: @article.id, recommendation: {
        email: @recommendation.email,
        title: @recommendation.article
      }
    end

    assert_redirected_to articles_path
  end

...
```

##### Run tests

```bash
rake test test
```

##### Add basic tests to Git

```bash
git add .
git commit -m "Add basic tests"
```

Para não deixar o tutorial demasiadamente longo, não faremos testes para todo o sistema. Porém, é recomendável que se tenha corbertura para grande parte do código.

##### Next step: [Continuous Integration](https://github.com/jp7internet/rails-apz/wiki/Continuous-Integration)
