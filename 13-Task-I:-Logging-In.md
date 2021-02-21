我们的产品让客户非常满意，短时间内我们就已经实现了一个可以给购买者使用的购物车。不过现在任何人都可以访问管理界面。她希望我们能够开发一个基础的管理系统，让用户登录后才可以进入管理员界面。

根据与客户的交谈，我们不太需要复杂的安全系统。只要能够通过用户名和密码确认即可。当用户信息确认后便可以使用所有的管理员操作。

## 迭代 I1：添加用户

让我们先创建一个 model 和数据库表对管理员用户名及密码进行处理。我们并不打算将密码存储为普通文本，而是处理为 digest hash 数据进行存储。要做这样的处理我们得先确认现在的数据库是否支持，hash 值并不会显示真实的密码，所以它并不能被用作填写于登录表单的密码值。

`rails generate scaffold User name:string password:digest`

我们声明密码为 `digest` 类型，这是由 Rails 提供的便利之一。现在运行一下 migration。

`rake db:migrate`

接下来我们打算实现 user model。

```ruby
# app/models/user.rb

class User < ActiveRecord::Base
  validate :name, presence: true, uniqueness: true
  has_secure_password
end
```

我们约束用户名必须填写并且唯一（也就是在数据库中没有两个用户可以使用相同的名字）。

接着是神秘的 `has_secure_password()`。

你一定见过有些表单会提示你在两个输入框中输入密码，以便他们能够验证这就是你想要输入的密码。这就是 `has_secure_password()` 的功能，它让 Rails 验证两个密码是否匹配。因为你在生成 User 的体系时声明了 `password:digest`，所以你需要添加这行验证。

下一步是将 Gemfile 中的 `bcrypt-ruby` 依赖去除注释。

```text
# Gemfile

# Use ActiveModel has_secure_password
gem 'bcrypt', '~> 3.1.7'
```

然后你要安装 gem。

`bundle install`

最后，重启服务。

刚才添加的代码是为了让我们可以在表单中显示密码确认输入域，这样我们才可以通过提交的用户名和密码给用户授权。

### 管理用户

通过添加 model 和表，我们已经拥有了管理用户 model 的基础框架。现在我们要对它做一些必须的调整。

我们先处理 controller。controller 中已经定义了 `index()`、`show()`、`new()`、`edit()`、`update()` 和 `delete()` 这些标准方法。正常情况下 Rails 会忽略来自 view 的密码 hash 值。所以在用户的事件中并没有太多需要 `show()` 的内容，除了用户名。因此在创建操作后我们要避免重定向至显示用户。我们应该重定向至用户首页并将用户名添加至 flash notice 中。

```ruby
# app/controllers/users_controller.rb

def create
  @user = User.new(user_params)

  respond_to do |format|
    if @user.save
      # Here's new line
      format.html { redirect_to users_url, notice: "User #{@user.name} was successfully created." }
      format.json { render :show, status: :created, location: @user }
    else
      format.html { render :new }
      format.json { render json: @user.errors, status: :unprocessable_entity }
    end
  end
end
```

更新操作也需要做类似的修改。

```ruby
# app/controllers/users_controller.rb

def update
  respond_to do |format|
    if @user.update(user_params)
      # Here's new line
      format.html { redirect_to users_url, notice: "User #{@user.name} was successfully updated." }
      format.json { render :show, status: :ok, location: @user }
    else
      format.html { render :edit }
      format.json { render json: @user.errors, status: :unprocessable_entity }
    end
  end
end
```

当处于用户首页时，我们通过用户名排序并将其返回给用户首页。

```ruby
# app/controllers/users_controller.rb

def index
  @users = User.order(:name)
end
```

controller 的修改暂时告一段落，下个目标是 view。index view 初始情况下并不会显示 notice 信息，所以我们要将其添加上。

```html
<!-- app/views/users/_form.html.erb -->

<div class="depot_form">

  <%= form_for(@user) do |f| %>
    <% if @user.errors.any? %>
      <div id="error_explanation">
        <h2><%= pluralize(@user.errors.count, "error") %> prohibited this user from being saved:</h2>

        <ul>
        <% @user.errors.full_messages.each do |message| %>
          <li><%= message %></li>
        <% end %>
        </ul>
      </div>
    <% end %>

    <fieldset>
      <legend>Enter User Details</legend>

      <div class="field">
        <%= f.label :name, 'Name:' %><br>
        <%= f.text_field :name, size: 40 %>
      </div>
      <div class="field">
        <%= f.label :password, 'Password:' %><br>
        <%= f.password_field :password, size: 40 %>
      </div>
      <div class="field">
        <%= f.label :password_confirmation, 'Confirm:' %><br>
        <%= f.password_field :password_confirmation, size: 40 %>
      </div>
      <div class="actions">
        <%= f.submit %>
      </div>
    </fieldset>
  <% end %>
</div>
```

最后将创建和编辑用户信息的表单进行修改。在表单中已经存在密码及密码确认输入域。通过添加 legend 和 fieldset 标签将页面的外观进行改进。然后在最外层的 `<div>` 标签中添加之前已经定义过的样式表 class。

导航至 [http://localhost:3000/users/new](http://localhost:3000/users/new) 查看一下界面。页面样式挺不错，可见下图：

![Entering user detail.png](https://i.loli.net/2020/12/24/xZWJinXITseUuQP.png)

在点击「Create User」后首页将重新显示，并且会附带一条 flash notice 信息。如果此时看看数据库，将会看到已经存储了相应的用户信息。

`sqlite3 -line db/development.sqlite3 "select * from users"`

和以前的工作步骤一样，我们需要修改相应的测试反应刚才完成的验证和重定向变动。我们先修改 `create()` 方法的测试。

```ruby
# test/controllers/users_controller_test.rb

test "should create user" do
  assert_difference('User.count') do
    # Here's new line
    post :create, user: { name: 'hank', password: 'secret', password_confirmation: 'secret' }
  end

  # Here's new line
  assert_redirected_to users_path
end
```

因为 `update()` 的重定向也已经变化，所以相应的测试也需要修改。

```ruby
# test/controllers/users_controller_test.rb

test "should update user" do
  patch :update, id: @user, user: { name: @user.name, password: 'secret', password_confirmation: 'secret' }
  # Here's new line
  assert_redirected_to users_path
end
```

接着要去除 fixture 中重复名字的用户。

```yml
# test/fixtures/users.yml

# Read about fixtures at http://api.rubyonrails.org/classes/ActiveRecord/FixtureSet.html

one:
  name: dave
  password_digest: <%= BCrypt::Password.create('secret') %>

two:
  name: sam
  password_digest: <%= BCrypt::Password.create('secret') %>
```

在 `password_digest` 字段我们使用了动态计算值的方式。这段代码插入了框架命令，并使用了与 Rails 计算密码一样的函数。

通过上述的工作我们已经能够管理自己的用户了。不过在管理用户的基础上需要限制只有管理员才可以进行相应的用户管理操作。

## 迭代 I2：向用户授权

对商店管理员添加登录功能是什么意思呢？

  - 提供一个可以输入用户名和密码的表单

  - 将已经登录的 session 记录下来，直到登出为止

  - 只允许登录的用户访问管理员操作的功能

虽然可以将以上逻辑都放置在一个 controller 内，但将其拆分至两个 controller 会更好，分别是让一个 session controller 负责登录和登出，另一个 controller 负责欢迎管理员。

`rails generate controller Sessions new create destroy`

`rails generate controller Admin index`

`SessionsController#create` action 要将管理员已经登录的信息记录在 session 中。我们打算将 `User` 对象的 `:user_id` 存储于 session 中。登录的逻辑代码如下：

```ruby
# app/controllers/sessions_controller.rb

def create
  user = User.find(name: params[:name])
  if user and user.authenticate(params[:password])
    session[:user_id] = user.id
    redirect_to admin_url
  else
    redirect_to login_url, alert: 'Invalid username/password combination!'
  end
end
```

我们在这段逻辑中也需要通过与 model 对象没有直接关联的表单数据创建信息。至于是如何操作的，我们就需要在 `session#new` 的模板中看看了。

```html
<!-- app/views/sessions/new.html.erb -->

<div class="depot_form">
  <% if flash[:alert] %>
    <p id="notice"><%= flash[:alert] %></p>
  <% end %>

  <%= form_tag do %>
    <fieldset>
      <legend>Please Log In</legend>
      <div>
        <%= label_tag :name, 'Name:' %>
        <%= text_field_tag :name, params[:name] %>
      </div>
      <div>
        <%= label_tag :password, 'Password:' %>
        <%= password_field_tag :password, params[:password] %>
      </div>
      <div>
        <%= submit_tag "Login" %>
      </div>
    </fieldset>
  <% end %>
</div>
```

上述表单与我们以前看过的都不太相同，它并没有使用 `form_for` 而是使用了 `form_tag`，它将创建一个 HTML `<form>` 标签。在表单中通过 `text_field_tag` 和 `password_field_tag` 辅助方法创建 `<input>` 标签，而且向每个辅助方法都传递了两个参数。第一个参数是输入域的名称，第二个参数是构成输入域的值。这种风格的表单允许我们将 `params` 结构的数据直接与表单域关联，并不需要 model 对象。在我们的示例中就是在表单中直接使用 `params` 对象。不过也可以通过向 controller 的实例变量赋值完成。

我们还通过 `label_tag` 辅助方法创建 `<label>` 标签。这个辅助方法也是接收两个参数。第一个参数是标签的名字，第二个参数是显示的标签内容。

下图中表单的输入域就是与 controller 交互的结果，通过 `params[:name]` view 获取了表单中用户名的值，当用户提交表单的时候，新的用户名也是通过同样的在方式在 controller 中使用。

![Parameters flow between controllers, tmeplates, and browsers.png](https://i.loli.net/2020/12/24/aQN9RZfJLIKgwD8.png)

如果用户成功登录，则将用户数据的 ID 存储于 session 中。接着就可以通过 session 是否有用户 ID 判断是否有管理员用户登录。

和你想的一样，登出操作的逻辑也不复杂。

```ruby
# app/controllers/sessions_controller.rb

def destroy
  session[:user_id] = nil
  redirect_to store_url, notice: 'Logged out'
end
```

接着要添加管理员登录后的第一个界面了。我们希望让界面显示的信息比较有价值，所以决定显示商铺中的订单总量。在 app/views/admin 路径中创建 index.html.erb 文件（在模板中将使用 `pluralize()` 辅助方法，它基于第一个参数可以生成 order 或 orders 量词单位）。

```html
<!-- app/views/admin/index.html.erb -->

<h1>Welcome</h1>

It's <%= Time.now %>
We have <%= pluralize(@total_orders, "order") %>
```

在 `index()` action 中要进行相应的统计。

```ruby
# app/controllers/admin_controller.rb

class AdminController < ApplicationController
  def index
    @total_orders = Order.count
  end
end
```

在管理员首页正式使用之前还有一个任务要完成。由于之前我们是通过框架生成器生成的 model 和路由，这次由于不需要数据模型所以只创建了 controller，也正因此我们没有了框架的便利性。Rails 也因此没有办法知道哪个 action 是负责 GET 请求，哪个 action 是负责 POST 请求，所以我们要通过编辑 config/routes.rb 文件对应关联信息。

```ruby
# config/routes.rb

Rails.application.routes.draw do
  get 'admin' => 'admin#index'

  controller :sessions do
    get 'login' => :new
    post 'login' => :create
    delete 'logout' => :destroy
  end
end
```

在之前处理分类页时我们已经接触过路由配置了。生成命令会为每个 action 添加指定的 `get` 声明。你也可以删除提供了 `sessions/new`、`sessions/create` 和 `sessions/destroy` 的路由。

在 `admin` 的示例中，我们将相应的 URL 进行了简化移除了 `index` 部分，并匹配至相应的 action。在 session action 的示例中，我们完全将 URL 进行定制化（将 `session/create` 一类简化为 `login`）。`login` 即匹配了 new action 也匹配了 update action，不同的是一个使用 GET 请求，另一个使用 POST 请求。

我们还进行了快捷声明，将 session 路由声明在一个 block 中，并将 block 传参给 `controller()` 类方法。这样书写的也更加易于阅读。我们还会在 309 页彻底地讲一讲路由文件中的操作。

在修改完路由配置后，我们可以登录后查看管理员界面了。就如下图一样：

![Administrative interface.png](https://i.loli.net/2020/12/24/g56wkaTcuytIEze.png)

不过我们还需要修改 session controller 中相应的功能测试。

```ruby
# test/controllers/sessions_controller_test.rb

require 'test_helper'

class SessionsControllerTest < ActionController::TestCase
  test "should get new" do
    get :new
    assert_response :success
  end

  test "should login" do
    dave = users(:one)
    post :create, name: dave.name, password: 'secret'
    assert_redirected_to admin_path
    assert_equal dave.id, session[:user_id]
  end

  test "should logout" do
    delete :destroy
    assert_redirected_to store_path
  end

  test "should login fail" do
    dave = users(:one)
    post :create, name: dave.name, password: 'Invalid Password'
    assert_redirected_to login_path
    assert_equal 'Invalid username/password combination!', flash[:alert]
  end

end
```

当向用户展示成果时，她指出我们并没有控制住对管理员界面的访问（毕竟这只是模拟登录）。

## 迭代 I3：限制访问

我们希望阻止没有登录的用户访问管理员界面，通过 Rails 的 `callback` 功能会很容易实现。

Rails callback 允许对 action 方法的调用进行拦截，并在调用继续之前添加需要的业务，然后再继续调用。在此示例中，我们通过 *before action* callback 拦截 admin controller 中的所有 action。通过拦截器校验 `session[:user_id]`，如果值存在且数据库中也有相应的数据，就断定用户已经登录，action 流程继续;如果情况相反，拦截器将重定向至登录页。

我们应该把这个方法放置在哪里？虽然可以直接将它放置在 admin controller 中，不过有点目光短浅，我们应该把它放置在 `ApplicationController` 中，也就是所有 controller 的父类。这个类位于 app/controllers/application_controller.rb 中。在代码中我们将此方法的访问进行了限制，目的是为了防止它被作为 action 访问。

```ruby
# app/controllers/application_controller.rb

class ApplicationController < ActionController::Base
  #...

  before_action :authorize

  protected

    def authorize
      unless User.find_by(id: session[:user_id])
        redirect_to login_url, notice: 'Please log in.'
      end
    end
end
```

`before_action()` 可以使所有 action 被调用前都需要经过 `authorize()` 方法。

不过这样做过犹不及，我们只是想限制应用中管理员操作的部分而已。

于是需要我们对 callback 配置再进行修改。有一种方式是**黑名单**，它将有错误倾向的操作都进行记录。不过**白名单**这种方式更加适合我们，我们可以列举不需要进行授权的 controller 或方法。只需要在 `StoreController` 中加入 `skip_before_action()` 即可。

```ruby
# app/controllers/store_controller.rb

class StoreController < ApplicationController
  include AccessCounter, CurrentCart

  before_action :increase_times, only: [:index]
  before_action :set_start
  # Here's new line
  skip_before_action :authorize

  #...
end
```

在 `SessionsController` 也一样。

```ruby
# app/controllers/sessions_controller.rb

class SessionsController < ApplicationController
  skip_before_action :authorize
  #...
end
```

还没有完，我们还要允许用户 create、update 和 delete 购物车。

```ruby
# app/controllers/carts_controller.rb

class CartsController < ApplicationController
  before_action :set_cart, only: [:show, :edit, :update, :destroy]
  # Here's new line
  skip_before_action :authorize, only: [:create, :update, :destroy]
  rescue_from ActiveRecord::RecordNotFound, with: :invalid_cart

  #...
end
```

也要允许他们购买商品。

```ruby
# app/controllers/line_items_controller.rb

class LineItemsController < ApplicationController
  include CurrentCart, AccessCounter
  before_action :set_start, only: [:create, :destroy]
  after_action :reset_times, only: [:create]
  before_action :set_line_item, only: [:show, :edit, :update, :destroy]
  # Here's new line
  skip_before_action :authorize, only: [:create, :destroy]

  #...
end
```

创建订单当然也需要允许（包括 `new` 的表单界面）：

```ruby
# app/controllers/orders_controller.rb

class OrdersController < ApplicationController
  include CurrentCart

  before_action :set_start, only: [:new, :create]
  before_action :set_order, only: [:show, :edit, :update, :destroy]
  skip_before_action :authorize, only: [:new, :create]

  #...
end
```

处理完授权逻辑后，现在访问 [http://localhost:3000/products](http://localhost:3000/products)，callback 方法将进行拦截然后向我们显示登录界面而不是商品表格。

不过糟糕的是将让我们的许多功能测试失败，因为许多请求都将重定向到登录页面而不是进行相应的操作。不过，可以通过在 `test_helper` 创建全局 `setup()` 方法，定义 `login_as()` 和 `logout()` 相应方法。

```ruby
# test/test_helper.rb

class ActiveSupport::TestCase
  #...

  # Add more helper methods to be used by all tests here...
  def login_as(user)
    session[:user_id] = users(user).id
  end

  def logout
    session.delete :user_id
  end

  def setup
    login_as :one if defined? session
  end
end
```

我们只在 session 已经被定义时在 `setup()` 方法中调用 `login_as()` 方法。这样可以有效防止在非 controller 的测试中也进行登录。

在向客户展示实现的功能时获得了客户的褒奖，也提出了一些需求，我们是否可以添加一个侧边栏并将用户和商品的管理放置其中？听到这里，我们能够展示和删除管理员用户吗？当然没问题！

## 迭代 I4：添加侧边栏，不少于一个管理员

现在我们要在侧边栏添加管理员的一些功能，当然只能在 `session` 中 `:user_id` 不为空的时候显示。

```html
<!-- app/views/layouts/application.html.erb -->

<!DOCTYPE html>
<html>
<head>
  <title>Depot</title>
  <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>
  <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>
  <%= csrf_meta_tags %>
</head>
<body class='<%= controller.controller_name %>'>
  <div id="banner">
    <%= image_tag("logo.png") %>
    <%= @page_title || "Pragmatic Bookshelf" %>
  </div>

  <div id="columns">
    <div id="side">
      <% if @cart %>
        <%= hidden_div_if(@cart.line_items.empty?, id: 'cart') do %>
          <%= render @cart %>
        <% end %>
      <% end %>
      <ul>
        <li><a href="http://www....">Home</a></li>
        <li><a href="http://www..../faq">Questions</a></li>
        <li><a href="http://www..../news">News</a></li>
        <li><a href="http://www..../contact">Contact</a></li>
      </ul>

      <!-- Here's new block -->
      <% if session[:user_id] %>
        <ul>
          <li><%= link_to 'Orders', orders_path %></li>
          <li><%= link_to 'Products', products_path %></li>
          <li><%= link_to 'Users', users_path %></li>
        </ul>
      <% end %>
      <div id="date_time"><%= Time.now.strftime("%Y-%m-%d %H:%M:%S") %></div>
    </div>
    <div id="main">
      <%= yield %>
    </div>
  </div>
</body>
</html>
```

现在所有的基础工作已经做好，登录后我们点击侧边栏的链接，便可以看见用户列表。让我们进行操作，看看是否会出现异常。

### 失去最后一个管理员后

用户列表就如同下图展示的一样，点击用户 dave 的删除链接，不出意外用户将被删除。不过出乎意料的是我们的界面变成了登录页面。刚才只是将管理员用户从系统中删除了而已，当下一个请求继续的时候授权失败了，所以应用也拒绝了我们继续待在管理员界面。如果还想继续使用管理员权限必须再次登录。

![Listing our users.png](https://i.loli.net/2020/12/24/l9E8yaTHXGmnkQc.png)

令人尴尬的是现在数据库已经没有用户信息，我们已经无法再次登录。

不过我们还可以通过命令行再添加一个用户。如果通过 `rails console` 命令，Rails 会启用 `irb` 工具，有所不同的是它是处于 Rails 应用的上下文中。也就是说你可以输入 Ruby 声明和查看响应值与应用完成交互。

于是就可以通过这种方式调用 user model，让它直接向数据库添加一个用户。

`rails console`

`User.create(name: 'dave', password: 'secret', password_conformation: 'secret')`

`User.count`

`>>` 是提示标识，在第一个命令之后，我们通过 `User` 类创建了一个新用户，第二个命令是为了确认我们已经向数据库添加了一条数据。输入完每个命令之后 `rails console` 都会显示相应代码的结果值（第一个命令中是显示 model 对象，第二个命令中是显示了总量）。

恐慌过去，我们已经可以再次登录应用。不过我们如何才能阻止同样的事情再次发生？有几个办法。比如，可以编写代码阻止删除当前用户本身。但是存在理论上的可能，A 在删除 B 的同时，B 也将 A 删除。我们得尝试一下其他方法。我们打算在数据库事务中删除用户，如果在删除用户后已经没有其他用户存在，就将事务回滚，把删除的用户再次存储。

要通过这种方式实现就需要 Active Record hook 方法。我们曾经见过这种方法，`validate` 就是 Active Record 调用的 hook 方法。Active Record 定义了大约 16 种钩子方法，每个钩子方法都在对象的特定生命周期被调用。现在我们要使用 `after_destroy()` 钩子方法，它将在 `delete` SQL 被执行后调用。如果此方法名称是公开可见的，它将很方便在 `delete` 的事务中调用，如果这个方法抛出异常事务也将回滚。钩子方法就像下面一样使用：

```ruby
# app/models/user.rb

class User < ActiveRecord::Base
  validates :name, presence: true, uniqueness: true
  has_secure_password
  # Here's new line
  after_destroy :ensure_one_admin_remains

  # Here's new block
  private

    def ensure_one_admin_remains
      if User.count.zero?
        raise "Can't delete last user"
      end
    end
end
```

这种方式的核心思想是通过异常确认在删除用户时出现错误。这个异常是为了达到两个目的，一个是在事务中抛出异常它将自动回滚。如果在删除之后 `users` 表无用户数据异常就将被抛出，于是便可以撤销删除操作并将最后一个用户再次存储回数据库。

其次，抛出的异常将回到 controller，在 controller 中我们可以使用 `begin/end` 代码块将其处理并在 flash 中向用户报告错误。如果你只是想影响事务而不将异常向更外部扩散，可以通过抛出 `ActiveRecord::Rollback` 异常处理，因为这个异常并不会被 `ActiveRecord::Base.transcation` 传递。

```ruby
# app/controllers/users_controller.rb

def destroy
  # Here's new block
  begin
    @user.destroy
    flush[:notice] = "User #{@user.name} deleted"
  rescue StandardError => e
    flash[:notice] = e.message
  end
  respond_to do |format|
    # Here's new line
    format.html { redirect_to users_url }
    format.json { head :no_content }
  end
end
```

这段代码还是会出现定时问题，当两个管理员都同时互删对方时问题就会出现。要处理这个问题需要更多的数据库知识，但现在我们暂时没有时间聊得更多。

事实上，本章讲述的登录是比较基础的，现在的许多应用已经通过插件来完成这项工作。

许多插件已经具备提供成熟模型的解决能力，相比我们此处的授权逻辑更加覆盖广泛，并且只需要少量的代码就可以产生效果。在 418 页已经编写了两个例子。

## 总结

结束这个迭代时我们完成了以下内容：

  - 通过 `has_secure_password` 将加密密码存储至数据库

  - 通过在 action 回调前调用 `authorize()` 方法，我们对管理员操作进行了访问控制

  - 了解了如何通过 `rails console` 直接与 model 交互（在误删最后一个用户后帮助我们跳出陷阱）

  - 了解如何通过事务阻止删除最后的用户

## 自习天地

下面的知识需要你自行学习：

  - 修改用户更新操作，在允许修改密码前要验证当前密码

  - 当系统在新机器上进行部署时，暂无管理员被存储在数据库中，所以也没有管理员可以登录。如果没有可登录的管理员也就无法创建管理员用户。修改相关逻辑代码，允许数据库没有管理员的情况下通过任意用户进行登录（通过这种方式快速创建一个真实的管理员）。

  - 尝试一下 `rails console`。试试创建 products、orders 和 line items。在验证失败情况下存储 model 对象，并查看相应的返回结果，你应该会看见返回 `false`。找出出错的原因。

  `prd = Product.new`

  `prd.save`

  `prd.errors.full_message`

  - 了解一下 `authenticate_or_request_with_http_basic()` 方法，如果 `request.format` 不是 `Mime::HTML` 时在 `:authorize` 回调中使用它。当功能正常运行时通过访问 Atom 推送进行测试。

  `curl --silent --user dave:secret http://localhost:3000/products/2/who_bought.atom`

  - 虽然我们已经对登录后的操作进行了相应的测试，不过对无登录情况下访问需要登录的数据时还没有测试。编写至少一个测试，在调用 `logout()` 后对需要授权的操作进行访问。

****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
