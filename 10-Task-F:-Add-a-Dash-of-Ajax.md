我们的客户希望在商店应用中增加对 Ajax 的支持。不过，什么是 Ajax 呢？

在以前（直到 2005 为止），浏览器被认为是愚笨的设备。当编写基于浏览器的应用时，你会向浏览器发送内容然后遗忘当前的会话。有时，用户会填写表单或者点击一个超链接，此时应用将会被输入的请求唤起。应用会向用户返回完整的页面以进行渲染，然后冗长的流程又将再度开启。目前我们的 Depot 应用也是如此。

但浏览器并没有这么愚笨（谁知道呢？）。其实它们可以运行代码。几乎所有的浏览器都可以运行 Javascript。并且 JavaScript 还可以通过浏览器在幕后与服务器端的应用交互，比如更新用户所看到的结果。Jesse James Garrett 命名这种风格的交互为 Ajax（曾经的意思为异步 JavaScript 及 XML，不过现在的意义为让浏览器变得不那么糟糕）。

所以，让我们的购物车 Ajax 化。现在我们要让当前的购物车在分类页的侧边栏显示，而不是通过另一个分离的购物车页面显示。然后，我们向修改后的购物车增加 Ajax 手段，让它不再重新刷新整个页面。

无论你何时使用 Ajax，以无 Ajax 的版本开启一个应用都是不错的选择，并且也可以循序渐进地介绍 Ajax 特性。这也正是我们现在所做的。一开始，我们要将购物车从自己的页面移动至侧边栏。

## 迭代 F1：迁移购物车

当前我们的购物车是由 CartController 中的 show action 与相应的 .html.erb 模板渲染。我们现在想将其移至侧边栏渲染。实际上，我们是要将购物车在展示所有分类的总局中显示。这种情况使用「**partial templates**」会更加便捷。

### Partial Templates

编辑语言让我们可以定义方法。一个方法就是拥有名称的一块代码，通过名字调用方法，相应的代码将运转。当然，我们也可以向方法传递参数，这使我们可以编写一块代码，并在多种不同情况下使用它。

你可以认为 Rails 的 partial templates（简称 **partials**）是 view 中的方法。一个 partial 简单说就是整体 view 中分离的一块 view。你可以在其他的模板中或 controller 中调用（渲染）一个 partial。就像方法一样，你也可以向 partial 传递参数，所以相同的 partial 也可以渲染不同的结果。

我们将在迭代中两次使用 partial。首先，让我们看一下购物车的展示：

```html
<!-- app/views/carts/show.html.erb -->
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h2>Your Pragmatic</h2>
<table>
  <% @cart.line_items.each do |item| %>
    <tr>
      <td><%= item.quantity %>&times;</td>
      <td><%= item.product.title %></td>
      <td class="item_price"><%= number_to_currency(item.total_price) %></td>
      <td class="item_remove_button"><%= button_to 'Remove Item', item, method: :delete, data: { confirm: 'Are you sure?' } %></td>
    </tr>
  <% end %>

  <tr class="total_line">
    <td colspan="2">Total</td>
    <td class="total_cell"><%= number_to_currency(@cart.total_price) %></td>
  </tr>
</table>
<%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' } %>
```

模板在表格中创建了一些行，用于展示购物车中的每一个商品。无论你何时看见这样的遍历，你可能都希望停下来并问问自己，模板中是否存在了太多逻辑。其实我们可以用 partial 将循环进行抽象（而且，正如我们所看见的，这个步骤也为我们使用 Ajax 提供了基础）。要完成这项任务，我们要利用你可以通过向方法传递集合以渲染 partial 模板的方式，而且在方法中将为每个集合中的元素自动调用 partial。让我们利用这个特性重写我们的购物车 view。

```html
<!-- app/views/carts/show.html.erb -->
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<h2>Your Pragmatic</h2>
<table>
  <%= render(@cart.line_items) %>

  <tr class="total_line">
    <td colspan="2">Total</td>
    <td class="total_cell"><%= number_to_currency(@cart.total_price) %></td>
  </tr>
</table>
<%= button_to 'Empty cart', @cart, method: :delete, data: { confirm: 'Are you sure?' } %>
```

这样就简洁多了。`render()` 方法会遍历传递给它的集合。partial 模板将作为一个简洁的其他模板文件存在（默认情况下 partial 模板在相同的路径下作为对象被渲染，并且使用表格名称作为名字）。不过为了保持 partials 名字与正式模板名字区分开，当 Rails 查找文件时会自动在 partial 名字前面添加一个下划线。那意味着我们需要命名 partial 为 \_line\_item.html.erb 并且将它放置在 app/views/line_items 路径下。

```html
<!-- app/views/line_items/_line_item.html.erb -->
<tr>
  <td><%= line_item.quantity %>&times;</td>
  <td><%= line_item.product.title %></td>
  <td class="item_price"><%= number_to_currency(line_item.total_price) %></td>
  <td class="item_remove_button"><%= button_to 'Remove Item', line_item, method: :delete, data: { confirm: 'Are you sure?' } %></td>
</tr>
```

这段代码还保留了一些细节。在 partial 模板内，我们通过与模板名匹配的变量名指向当前对象。在这个示例中，partial 被命名为 line_item，所以在 partial 中我们预计有个叫做 line_item 的变量。

所以，现在我们已经梳理好了对于购物车的展示，但还没有将它移至侧边栏。我们要再次访问布局文件以完成这个任务。如果我们已经有了展示购物车的 partial 模板，我们便可以在侧边栏中嵌入如下的调用：

`render("cart")`

但 partial 如何知道哪里可以找到 cart 对象？一种方式是通过赋值。在布局中，我们能够访问到在 controller 中赋值的 @cart 实例变量。这表示在布局的 partial 中也可以调用。不过，这有点像调用一个方法并且向它传递一个全局变量作为参数。尽管能够运行，但代码并不美观，而且也提高了耦合度（高耦合会使程序变得脆弱和难以维护）。

现在我们拥有了一个关于 line item 的 partial，我们也将对购物车作类似的操作。首先，我们将创建 \_cart.html.erb 模板。它将基于 carts/show.html.erb 模板，不过是使用 cart 而不是 @cart，而且也不会有提示。（一个 partial 调用另一个 partial 也是可行的）。

```html
<!-- app/views/carts/_cart.html.erb -->
<h2>Your Cart</h2>
<table>
  <%= render(cart.line_items) %>

  <tr class="total_line">
    <td colspan="2">Total</td>
    <td class="total_cell"><%= number_to_currency(cart.total_price) %></td>
  </tr>
</table>
<%= button_to 'Empty cart', cart, method: :delete, data: { confirm: 'Are you sure?' } %>
```

不重复自己（DRY）是 Rails 的准则之一，我们现在也要按照这个准则工作。现在两个文件将是同步的，因此不会有太多问题，但是使用一套调用 Ajax 的逻辑和一套禁用 Javascript 的逻辑会导致问题。让我们避免这些问题，并且替换原始模板中的内容，使用 partial 进行渲染。

```html
<!-- app/views/carts/show.html.erb -->
<% if notice %>
<p id="notice"><%= notice %></p>
<% end %>

<%= render @cart %>
```

现在我们将修改应用的布局，将新的 partial 放置于侧边栏。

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
      <div id="cart">
        <%= render @cart %>
      </div>
      <ul>
        <li><a href="http://www....">Home</a></li>
        <li><a href="http://www..../faq">Questions</a></li>
        <li><a href="http://www..../news">News</a></li>
        <li><a href="http://www..../contact">Contact</a></li>
      </ul>
      <div id="date_time"><%= Time.now.strftime("%Y-%m-%d %H:%M:%S") %></div>
    </div>
    <div id="main">
      <%= yield %>
    </div>
  </div>
</body>
</html>
```

接着我们需要对 store controller 作出些小改动。当调用 store 的 index action 时我们调用了布局，不过这里并没有赋值 @cart。不过进行补救也不复杂。

```ruby
# app/controllers/store_controller.rb

class StoreController < ApplicationController
  include AccessCounter, CurrentCart

  before_action :increase_times, only: [:index]
  before_action :set_start

  def index
    @products = Product.order(:title)
  end
end
```

最后，我们要修改购物车的样式，之前的样式只是应用在 CartController 的输出内容上，现在当购物车出现在侧边栏时也要应用样式。再提一下，SCSS 使我们只修改一个地方即可完成变化，它会处理所有内嵌定义。

```css
// app/assets/stylesheets/carts.css.scss

// Place all the styles related to the Carts controller here.
// They will automatically be included in application.css.
// You can use Sass (SCSS) here: http://sass-lang.com/

.carts, #side #cart {
  .item_price, .total_line {
    text-align: right;
  }

  .total_line .total_cell {
    font-weight: bold;
    border-top: 1px solid #595;
  }

  .item_remove_button {
    padding-left: 10px;
  }
}
```

只要购物车数据是共享的，它无论在哪个位置显示都是一样的，但没有需求说明不同位置的显示需要是一致的。实际上，绿色背景上的黑色字体难以阅读，所以让我们为显示在侧边栏的购物车表格提供额外的样式。

```css
// app/assets/stylesheets/application.css.scss
#side {
  float: left;
  padding: 1em 2em;
  width: 21em;
  background: #141;

  form, div {
    display: inline;
  }

  input {
    font-size: small;
  }

  #cart {
    font-size: smaller;
    color: white;

    table {
      border-top: 1px dotted #595;
      border-bottom: 1px dotted #595;
      margin-bottom: 10px;
    }
  }

  // ...
}
```

如果在向购物车添加了商品后你应该看到的页面如下图。接着我们就可以等待 Webby 奖的提名了。

![the cart is in the sidebar.png](https://i.loli.net/2020/12/15/esH3FZv4gj6rzxB.png)

### 修改流程

现在我们已经在侧边栏显示了购物车内容，接下来我们要修改 「Add to Cart」按钮的运作过程。相比之前展示另一个购物车页面，现在购物车的内容必须通过刷新主页完成。

修改也十分简单。在 create action 结束时，我们让浏览器重定向至主页即可。

```ruby
# app/controllers/line_items_controller.rb

def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product.id)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_url }
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

因此，现在我们拥有了一个商店，并且在侧边栏显示着购物车内容。当我们点击添加一件商品至购物车时，当前页面会刷新显示更新后的购物车内容。然而，如果我们的分类比较多，重新显示会花费比较多的时间。它将占用较多的带宽和服务器资源。所幸，我们还可以通过 Ajax 技术改善它。

## 迭代 F2：创建基于 Ajax 的购物车

Ajax 让我们可以编写在浏览器中运行的代码与服务器端应用进行交互。在这个事例中，我们希望 Add to Cart 按钮能够在后台运行，调用 LineItems controller 中的 create action。服务端也只用下发购物车的 HTML 内容，然后我们将服务端更新的内容替换侧边栏的购物车。

此时，我们通常通过编写 JavaScript 在浏览器中运行，并在服务端编写代码与 JavaScript 交互（可能会使用一些技术，例如 JavaScript Object Notation [JSON]）。好消息是在 Rails 中这一切对我们都是隐藏的。我们可以做到所有我们需要通过 Ruby 处理的工作（以及众多多 Rails 辅助方法的支持）。

在添加 Ajax 至应用中时的注意点是需要小步前进。因此，让我们从基础的开始。让我们修改分类页面，使它能够发送 Ajax 请求给服务端应用，并且服务端响应包含更新后的购物车的 HTML 代码。

在首页中，我们通过 button_to() 创建 create action 的链接。我们希望使用一个 Ajax 请求进行替换。要完成这项任务，我们得先在调用时添加 `remote: true` 参数。

```html
<!-- app/views/store/index.html.erb -->
<% if notice %>
  <p id="notice"><%= notice %></p>
<% end %>

<h1>
  Your Pragmatic Catalog
  <span>accessed <%= pluralize(@access_times, 'time') %></span>
</h1>

<% cache ['store', Product.latest] do %>
  <% @products.each do |product| %>
    <% cache ['entry', product] do %>
      <div class="entry">
        <%= image_tag(product.image_url) %>
        <h3><%= product.title %></h3>
        <%= sanitize(product.description) %>
        <div class="price_line">
          <span class="price"><%= number_to_currency(product.price, unit: "￥") %></span>
          <%= button_to 'Add to Cart', line_items_path(product_id: product), remote: true %>
        </div>
      </div>
    <% end %>
  <% end %>
<% end %>
```

到目前为止，我们已经为浏览器向应用发送请求作好了准备。下一步是让应用返回一个响应。现在的计划是创建表现购物车更新后的 HTML 代码片段，并且要将这段 HTML 代码嵌入浏览器的内部表现结构中，还要以相应的文档内容显示，这种形式命名为 Document Object Model（DOM）。通过维护 DOM，我们可以在用户的眼前展示变化的内容。

首先需要修改的是阻止 create action 将 JavaScript 的请求重定向至主页。我们可以通过调用 respond_to() 方法表达我们希望以 .js 格式完成响应。

初看之下这种语法让人惊喜，不过简单来说它就是一个方法的调用，并且还可以选择性地将 block 作为参数传入。我们已经在 44 页详细讲过 block。后面我们将在 318 页详细讲述 respond_to() 方法的细节。

```ruby
# app/controllers/line_items_controller.rb
def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product.id)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_url }
      # Here's new line
      format.js
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

由于这些修改，当 create 完成处理 Ajax 的请求后， Rails 将查找 create 模板进行渲染。

Rails 支持生成 JavaScript 的模板，JS 就表示 JavaScript。一个 .js.erb 模板是在浏览器中通过 JavaScript 完成我们想做的事情的一种方式，所有的一切只需要编写服务器端的 Ruby 代码即可。让我们编写我们的第一个 .js.erb 文件：create.js.erb。它将放置在 app/views/line_items 路径下，就像任何其他的 line items 的 view 一样。

```js
// app/views/line_items/create.js.erb
$('#cart').html("<%= escape_javascript render(@cart) %>")
```

这个简洁的模板在告知浏览器，让它将 id="cart" 的 HTML 节点替换为当前内容。

我们要分析一下它是怎样做到的。

基于简洁和方便，jQuery 库的别名被写为 「**$**」，多数情况下都是这样使用 jQuery。

第一次调用 `$('#cart')` 是让 jQuery 查找 id 为 cart 的 HTML 节点。`html()` 方法会将第一个参数结果作为当前节点的替换内容。替换内容是通过 @cart 对象调用 render() 方法获取。最后方法的输出是经由 `escape_javascript()` 辅助方法将 Ruby 字符串转换为可接收的格式输入 JavaScript。

要注意的是这个脚本在浏览器中执行。在服务端执行的部分只是 `<%=` 及 `%>` 的分隔符中的部分。

它正常运作吗？这很难在书中展示，不过它确实正常运行的。确认你已经重载了首页，并且获取了远程版本的表单和 JavaScript 库到浏览器中。接着，点击任意 Add to Cart 按钮。你应该可以看见侧边栏的购物车已经更新。而且你并不会看到任何浏览器重新加载页面的迹象。此时我们已经创建了一个 Ajax 应用。

### 解决问题

尽管 Rails 让 Ajax 变得十分简单，但它并不能让 Ajax 万无一失。并且，由于你正在处理的迭代附有许多技术，当 Ajax 出问题时我很难查出其原因。这也是你应该逐步添加 Ajax 函数的原因之一。

如果你的 Depot 应用没有正常显示 Ajax 的效果，这里有一些提示以供参考：

  - 查看你的浏览器是否有特别的设置强制重新加载页面中的所有内容？有时，浏览器会使用本地页面资源缓存版本，这会导致测试变得混乱。现在是一个不错的时机，你可以进行一次完全的重新加载。

  - 是否出现错误报告？查看一下 logs 路径中的 development.log 文件。也可以查看一下 Rails 的服务端窗口，因为有些错误是显示在控制台中。

  - 查看日志文件时，你是否看到 create action 的输入请求？如果没有，也就说明浏览器没有发起 Ajax 请求。如果 JavaScript 已经被加载过（在浏览器中使用 Source 视图将显示相应的 HTML 内容），或许你的浏览器无法执行 JavaScript？

  - 有些读者报告说，他们需要将应用重启才能使 Ajax 版本的购物车生效

  - 如果你是使用 IE 浏览器，它可能是在兼容模式下运行，这种模式会向下兼容旧版的 IE，不过却是以破碎的方式运行。IE 可以切换至标准模式，如果被下载的页面首行是 DOCTYPE 开头的话会使 Ajax 更好地运行。我们的布局文件就是这样使用的：`<!DOCTYPE html>`

### 用户永不满足

我们感到十分开心。我们亲手修改了一些代码，这使我们的 Web 1.0 应用已经支持 Web 2.0 的 Ajax 高速交互。我们迫不急待地邀请客户来观看新应用。一开始我们就直接点击 Add to Cart 按钮并向她展示效果，我们知道自己期望的称赞即将到来。不过，她看起来很惊讶。「你们叫我过来就是看 bug 的吗？」她问道。「你点击了按钮但什么也没有发生」。

我们耐心地向她解释其实这背后已经发生了许多活动。看看侧边栏的购物车。当我们添加商品时，数量从 4 变成了 5。

她说：「哦，我没有注意到」。如果她都没有注意到页面的更新，那其他的用户更不会注意到了。我们是时候强化一下用户界面了。

## 迭代 F3：改变高亮

Rails 包含了许多 JavaScript 库。其中之一是 jQuery UI 库，它可以让你装饰网站界面，产生相应的视觉效果。其中一种效果是著名的 Yellow Fade Technique。这种技术可以将浏览器中的元素高亮显示，默认情况下它将背景色刷新为黄色，然后再逐渐隐藏回复为白色。我们可以看见下图就是 Yellow Fade Technique 应用在购物车上的效果，图片在最后恢复显示原先的购物车。用户点击 Add to Cart 按钮，商品数量会变化为 2，并且相应的行也会闪烁高亮。几秒钟后它将会回复原来的背景色。

![Our cart with the Yellow Fade Technique.png](https://i.loli.net/2020/12/16/7dADascyRNeGinw.png)

安装 jQuery UI 库十分简单。首先在 Gemfile 中添加一行代码。

```txt
// Gemfile

gem 'jquery-rails'
// Here's new line
gem 'jquery-ui-rails'
```

在运行 `bundle install` 命令后就安装完成。

`bundle install`

在命令运行完成后重启服务。

现在我们已经拥有了可以在应用中使用的 jQuery UI 库，我们要修改一下以展示我们需要的效果。我们通过在 app/asserts/javascripts/application.js 中添加代码实现。

```js
// app/asserts/javascripts/application.js

// This is a manifest file that'll be compiled into application.js, which will include all the files
// listed below.
//
// Any JavaScript/Coffee file within this directory, lib/assets/javascripts, vendor/assets/javascripts,
// or any plugin's vendor/assets/javascripts directory can be referenced here using a relative path.
//
// It's not advisable to add code directly here, but if you do, it'll appear at the bottom of the
// compiled file.
//
// Read Sprockets README (https://github.com/rails/sprockets#sprockets-directives) for details
// about supported directives.
//
//= require jquery

// Here's new line
//= require jquery-ui/effects/effect-blind

//= require jquery_ujs
//= require turbolinks
//= require_tree .
```

我们可以看看 97 页的 asserts/stylesheets/application.css 文件。它与上面的 js 文件非常相似，不过它是一个样式表而上面的文件是一个 JavaScript。要注意的是这行代码使用是点符号而不是下划线，要知道并不是所有的插件库作者都使用相同的命名约定。

让我们利用这个三方库向购物车添加上面所描述的高亮效果。只要购物车中的商品被更新（无论是新增的商品还是增加了数量）都改变它的背景色。就算整个页面没有刷新，这样也可以让用户更加清楚哪里发生了变化。

我们要解决的第一个问题是如何区分最近在购物车中更新的是哪个商品。目前，每个商品都只是单纯的 `<tr>` 元素。我们需要通过一种方式标识最近修改的那个。这个工作需要在 LineItemsController 中处理。并且将当前商品赋值给一个实例变量，然后依据此方式传递给相应的模板。

```ruby
# app/controllers/line_item_controller.rb

def create
  product = Product.find(params[:product_id])
  @line_item = @cart.add_product(product.id)

  respond_to do |format|
    if @line_item.save
      format.html { redirect_to store_url }

      # Here's new line
      format.js { @current_item = @line_item }
      format.json { render :show, status: :created, location: @line_item }
    else
      format.html { render :new }
      format.json { render json: @line_item.errors, status: :unprocessable_entity }
    end
  end
end
```

在 \_line\_item.html.erb partial 中，我们可以校验正在渲染的商品是否就是修改的那个。如果是的话，我们将其 id 标记为 current_item。

```html
<!-- app/views/line_items/_line_item.html.erb -->

<!-- Here's new block -->
<% if line_item == @current_item %>
  <tr id="current_item">
<% else %>
  <tr>
<% end %>
  <td><%= line_item.quantity %>&times;</td>
  <td><%= line_item.product.title %></td>
  <td class="item_price"><%= number_to_currency(line_item.total_price) %></td>
  <td class="item_remove_button"><%= button_to 'Remove Item', line_item, method: :delete, data: { confirm: 'Are you sure?' } %></td>
</tr>
```

作为两个主要修改的结果，最后更新的 `<tr>` 元素将被标记为 `id="current_item"`。现在我们只需要让 JavaScript 改变相应商品的背景色，再逐渐回复原本的背景色，这样便可以抓住别人的眼球。我们在 create.js.erb 模板中处理这些逻辑。

```js
// app/views/line_items/create.js.erb

$('#cart').html("<%= escape_javascript render(@cart) %>");

// Here's new line
$('#current_item').css({'background-color':'#88ff88'}).
  animate({'background-color':'#114411'}, 1000);
```

可以看到我们通过向 $ 函数传递 `'#current_item'` 参数区分出我们想应用显示效果的浏览器元素的。接着我们调用 css() 方法设置初始的背景色，接着调用 animate() 方法将背景色在 1000 毫秒过渡回原来的颜色，通常相当于 1 秒钟的时间。

完成修改后，点击任意的 Add to Cart 按钮，你会看见购物车中的商品颜色在回复为原始颜色之前将显示为亮绿色。

## 迭代 F4：隐藏空购物车

## 迭代 F5：使图片可点击

## 测试 Ajax 的修改

## 总结

## 自习天地

****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
