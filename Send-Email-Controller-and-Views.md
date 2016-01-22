## Send Email Controller and Views

##### Create recommendation model

```bash
nano app/models/recommendation.rb
```

```ruby
class Recommendation
  include ActiveModel::Model
  attr_accessor :article, :email

  validates :email, presence: true, format: { with: /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\z/i }

  def send?
    ArticleMailer.recommend(article, email).deliver_later
  end

end
```

O attr_accessor automaticamente inclui os métodos para acessar e modificar as variáveis article e email.

O include ao "ActiveModel::Model" disponibiliza os métodos presentes nesse módulo.

##### Generate recommendation controller

```bash
rails g controller Recommendations new --no-helper --no-assets --no-test-framework
```

##### Config recommendations as a nested resource for articles

```bash
nano config/routes.rb
```

```ruby
...
  resources :articles do
    resources :recommendations, only: [:new, :create]
  end
...
```

Estamos restringindo as rotas porque não utilizaremos as demais.

Os "nested resources" permitem criar uma camada MVC filha. Assim só conseguiremos ter recomendações relacionadas a um artigo pai.

##### Add recommendations link

```bash
nano app/views/articles/index.html.erb
```

```erb
...
<th>Title</th>
<th>Content</th>
<th>Author</th>
<th colspan="4"></th>
...
<td><%= article.author.name if article.author %></td>
<td><%= link_to 'Recommend', new_article_recommendation_path(article) %></td>
<td><%= link_to 'Show', article %></td>
...
```

##### Customize recommendations controller

```bash
nano app/controllers/recommendations_controller.rb
```

```ruby
class RecommendationsController < ApplicationController
  before_action :set_article

  # GET /articles/1/recommendation/new
  def new
    @recommendation = Recommendation.new({ article: @article })
  end

  # POST /articles/1/recommendations
  # POST /articles/1/recommendations.json
  def create
    @recommendation = Recommendation.new({
        article: @article,
        email: recommendation_params[:email]
    })
    respond_to do |format|
      if @recommendation.valid? && @recommendation.send?
        format.html { redirect_to articles_url, notice: 'Recommendation was successfully created.' }
        format.json { render json: @recommendation }
      else
        format.html { render :new }
        format.json { render json: @recommendation.errors, status: :unprocessable_entity }
      end
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_article
      @article = Article.find(params[:article_id])
    end

    # Never trust parameters from the scary internet, only allow the white list through.
    def recommendation_params
      params.require(:recommendation).permit(:email)
    end
end
```

##### Restart Rails server

```bash
rails s
```

##### Send recommendation using cURL (TODO: Fix nil return)

```bash
curl -H "Accept: application/json" \
     http://localhost:3000/articles/1/recommendations \
     --data "recommendation[email]=debug@jp7.com.br"
```

##### Create recommendations views

```bash
nano app/views/recommendations/_form.html.erb
```

```erb
<%= render 'layouts/flash' %>

<%= simple_form_for([@article, @recommendation]) do |f| %>
  <%= f.input :email %>
  <%= f.button :submit, class: 'btn btn-primary' %>
<% end %>
```

```bash
nano app/views/recommendations/new.html.erb
```

```erb
<h1>New Recommendation</h1>
<%= render 'form' %>
<%= link_to 'Back', authors_path %>
```

##### Send recommendation using the browser

```bash
open http://localhost:3000/articles/1/recommendations/new
```

##### Add Email Controllers and Views to Git

```bash
git add .
git commit -m "Add email controllers and views"
```

##### Next step: [Captcha](https://github.com/jp7internet/rails-apz/wiki/Captcha)
