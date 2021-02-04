Action Pack 处于 Rails 应用的核心地位。它由三个 Ruby 模块组成，分别是 ActionDispatch、ActionController 和 ActionView。Action Dispatch 负责将路由导航至 controller。Action Controller 负责将请求转换为响应。Action View 被 Action Controller 用来格式化响应内容。

有一个实例，在 Depot 应用中，我们可以将应用的根路径（/）路由至 StoreController 的 `index()` 方法中。当 action 方法结束后，app/views/store/index.html 模板将被渲染。这些工作都是由 Action Pack 中的组件合作完成。

结合这三个子组件即可支持输入请求和输出响应的流程。在本章中，我们会学习 Action Dispatch 和 Action Controller。在下一章中再了解 Action View。

当我们学习过 Action Record 后已经知道它是一个独立的库，所以也可以将它应用于非 web 类型的 Ruby 应用中。但 Action Pack 不同，尽管它可以直接作为框架使用，但通常我们不会这样选择。相反，你更应该选择选择由 Rails 提供的集成使用方式。Action Controller、Action View 和 Action Record 都要处理请求，而 Rails 将它们都组织到一致的环境中（而且易用）。由于这些原因，我们需要在 Rails 环境中学习 Action Controller。首先我们要学习 Rails 应用如何处理请求。我们将深入到路由细节中以及 URL 的处理中。接着了解如何在 controller 中编写代码。最后，对 session、flash 和回调都会进行讲解。

## 向 Controller 分发请求

通常最简单的形式是，web 应用接收来自浏览器的请求并处理它，然后将响应结果返回。

首先要展开讲解的问题是应用如何知道怎样处理请求？购物车应用知道接收到请求后便展示商品清单，可以将商品添加至购物车，创建订单等等。但它是如何请求导航至相应的代码呢？

Rails 提供了两种方式定义如何导航请求：其中一种较繁复，只有在需要的时候再使用，另一种较方便，我们通常都使用它。

较繁复的方式需要我们直接定义 URL 与 action 的匹配，其中要包括匹配模式、描述及条件。较方便的方法只需要定义基于资源的路由即可，就像我们定义的 model 一样。由于较方便的方式是基于繁复的方式构建，所以你可以自由地组合两种方法。

在所有的例子中，Rails 都会将 URL 请求中的信息编码，然后再调用 Action Dispatch 决定该请求应该做什么。真实的请求处理更加灵活，但在最后 Rails 还是会确定处理该请求的 controller 名字，当然还包括请求参数列表。在处理请求时，请求携带的参数或 HTTP 请求方法都将用来定位目标 controller 中的 action。

Rails 路由支持 URL 与 action 之间的匹配，而且 action 是基于请求的 URL 和 HTTP 方法。我们要学习基于 URL-by-URL 且使用匿名或命名的路由是如何做到的。Rails 也支持一种更高级别的方式创建一组路由。要理解这些行为的动机，我们需要先了解一些 Representational State Transfer 的相关知识。

### REST：Representational State Transfer（表述性状态传递）

关于 REST 的设计和想法是在 Roy Fielding 2000 年的博士论文中得到正式讲解。通过 REST 服务端和客户端便可以通过无状态的连接交流。所有关于交互状态的信息都被编码至服务器与客户端之间的请求和响应中。更长周期的状态被作为一组可识别资源保存在服务器端。客户端通过一组定义明确的（有严格限制的）识别信息（也就是 URL）访问这些资源。REST 通过展现的内容区分资源的内容。REST 就是设计来支持高度可伸缩计算，并且约束应用体系进行解耦。

在上述描述中有许多抽象的概念。在实际生产中 REST 又意味着什么？

首先，RESTful 的方法行为就要求网络开发人员了解他们在什么时间和地点可以缓存请求的响应。这就允许通过网络推送的加载，增加的性能和降低延迟时的弹性。

其次，由 REST 产生的约束导致应用更易于编写（及维护）。RESTful 应用不需要考虑访问远程服务的实现，只需要向一组资源提供合规的（也是简洁的）接口即可。应用实现列举、创建、编辑和删除资源的方法，剩下的交由客户端处理。

让我们讲得更具体一点。在 REST 中，我们通过一组简单的动词表示对一组丰富的名词的操作。如果是使用 HTTP，动词与 HTPP 方法（GET、PUT、PATCH、POST 和 DELETE）对应。名词就是应用中的资源，我们使用 URL 命名资源。

在 Depot 中，我们创造了一些资源，包括 product，其中隐含了两个资源。第一个是独立的商品，由每一个组成一个资源后就产生了第二个资源，也就是一组商品。

要获取所有商品的列表一般通过 HTTP GET 请求并使用 /products 地址。要得到单独的资源我们也可以指定它。Rails 的方式是提供一个主键（在这里是一般是 ID）。同样也是使用 GET 请求，不过这次的地址变为 /products/1。

如果要创建一个新的商品，可以通过 /products 路径直接使用 POST 请求完成，不过需要携带添加的商品信息。不错，你会发现这里与获取商品列表的地址是一样的。如果你使用 GET 请求将得到一组商品，如果使用 POST 请求就新增一个商品。

更加深入一些，我们已经知道如何检索商品信息了，只需要通过 /products/1 发送 GET 请求即可。如果要更新商品信息，也是使用这个 URL，不过要使用 HTTP PUT 请求。

按照讲述的知识，或许我们的系统已经可以为用户所用，但是还有一组资源需要处理。REST 也是在告知我们要使用一组动词（GET、POST、PATCH、PUT 和 DELETE）及相匹配的 URL（/users、/users/1 等等）。

同时我们也了解到一些关于 REST 的约束。我们已经熟悉 Rails 约束的方式，按照这种方式我们便可以将应用按指定的方式结构化。目前，REST 哲学告诉我们，我们还需要将应用的接口结构化。严格按此执行的话我们的应用将会更加简洁。

Rails 直接支持这种类型的接口，它增加了一种宏路由工具，叫做 *resources*。我们需要回到 config/routes.rb 文件中学习相关知识。

```ruby
Depot::Application.routes.draw do
  resources :products
end
```

`resources` 将向应用添加 7 个新路由。按照这种配置，它会假设应用已经存在 ProductsController，并且包含指定名称的 action。

你可以看看为我们生成的路由，通过 `rake routes` 命令可以查看路由列表。

| Prefix       | Verb   | URI Pattern                                                             |
|--------------|--------|-------------------------------------------------------------------------|
|              |        | Controller#Action                                                       |
| products     | GET    | /products(.:format) {:action=>"index", :controller=>"products"}         |
|              | POST   | /products(.:format) {:action=>"create", :controller=>"products"}        |
| new_product  | GET    | /products/new(.:format) {:action=>"new", :controller=>"products"}       |
| edit_product | GET    | /products/:id/edit(.:format) {:action=>"edit", :controller=>"products"} |
| product      | GET    | /products/:id(.:format) {:action=>"show", :controller=>"products"}      |
|              | PATCH  | /products/:id(.:format) {:action=>"update", :controller=>"products"}    |
|              | DELETE | /products/:id(.:format) {:action=>"destroy", :controller=>"products"    |

所有的路由定义都按照分栏格式显示。在你的屏幕上将逐行显示，为了适应书籍纸张所以分断为两行显示。每列分别表示路由名称，HTTP 方法，路由地址和路由描述。

小括号中的字段是地址中的选填部分。分号前面的字段名是用于路径匹配部分放置于其中的变量，以便稍后的 controller 进行处理。

现在我们要看看 7 个 controller action 关联的路由。尽管我们已经创建了路由用于管理应用，但还是要展开谈谈资源，毕竟这 7 个方法是资源路由都需要的。

index：返回一组资源

create: 根据 POST 请求提供的数据创建一个新资源，并将其添加至资源组中

new: 构建一个新资源并将其传送给客户端。此资源并不需要保存于服务器，`new` action 相当于创建了一个空表单，由客户端填充其中的数据。

show: 返回由 params[:id] 指定的资源内容

update: 使用请求携带的数据更新由 params[:id] 指定的资源内容

edit: 返回由 params[:id] 指定的资源，以便填充编辑使用的表单。

destroy: 删除由 params[:id] 指定的资源

从中你会发现 7 个 action 包含了四个基本的 CRUD 操作（创建、读取、更新和删除）。同时还包含一个用于列举资源的 action 和两个辅助 action 返回新的和已经存在的资源，方便客户端编辑相应的表单。

如果由于某些原因你不需要所有的 7 个 action，通过 `:only` 或 `:except` 限制由 `resources` 产生的 action。

 `resources :comments, except: [:update, :destroy]`

这些路由都是命名路由，你可以通过辅助方法获取它们，比如 `products_url` 和 `edit_product_url(id: 1)`。

每个路由都是被一个可选填格式的区分器定义。在 318 页可以了解更多关于格式的细节。

接下来看看 controller 中的代码：

```ruby
class ProductsController < ApplicationController
  before_action :set_product, only: [:show, :edit, :update, :destroy]
  # GET /products
  # GET /products.json
  def index
    @products = Product.all
  end

  # GET /products/1
  # GET /products/1.json
  def show
  end

  # GET /products/new
  def new
    @product = Product.new
  end

  # GET /products/1/edit
  def edit
  end

  # POST /products
  # POST /products.json
  def create
    @product = Product.new(product_params)

    respond_to do |format|
      if @product.save
        format.html { redirect_to @product,
          notice: 'Product was successfully created.' }
        format.json { render action: 'show', status: :created,
          location: @product }
      else
        format.html { render action: 'new' }
        format.json { render json: @product.errors,
          status: :unprocessable_entity }
      end
    end
  end

  # PATCH/PUT /products/1
  # PATCH/PUT /products/1.json
  def update
    respond_to do |format|
      if @product.update(product_params)
        format.html { redirect_to @product,
          notice: 'Product was successfully updated.' }
        format.json { head :no_content }
      else
        format.html { render action: 'edit' }
        format.json { render json: @product.errors,
          status: :unprocessable_entity }
      end
    end
  end

  # DELETE /products/1
  # DELETE /products/1.json
  def destroy
    @product.destroy
    respond_to do |format|
      format.html { redirect_to products_url }
      format.json { head :no_content }
    end
  end

  private
    # Use callbacks to share common setup or constraints between actions.
    def set_product
      @product = Product.find(params[:id])
    end

    # Never trust parameters from the scary internet, only allow the white
    # list through.
    def product_params
      params.require(:product).permit(:title, :description, :image_url, :price)
    end
end
```

每个 RESTful 的操作都有对应的 action，action 方法前的注释也展示了调用 URL 的格式。

其中许多 action 都含有 `respond_to()` block。就像我们在 135 页看到的一样，Rails 通过它决定传递响应的方式。脚手架生成器自动创建与请求对应的 HTML 或 JSON 信息的响应。我们稍后再探讨相关内容。

由生成器生成的 view 十分粗陋。需要特别关注的是必须通过正确的 HTTP 方法向服务器发送请求。比如，index action 的 view 如下：

```html
<h1>Listing products</h1>


<% @products.each do |product| %>
<% end %>
<table><tbody><tr class="<%= cycle(&#39;list_line_odd&#39;, &#39;list_line_even&#39;) %>">
    <td>
      <%= image_tag(product.image_url, class: 'list_image') %>
    </td>
    <td class="list_description">
      <dl>
        <dt><%= product.title %></dt>
        <dd><%= truncate(strip_tags(product.description), length: 80) %></dd>
      </dl>
    </td>
    <td class="list_actions">
      <%= link_to 'Show', product %><br>
      <%= link_to 'Edit', edit_product_path(product) %><br>
      <%= link_to 'Destroy', product, method: :delete,
                  data: { confirm: 'Are you sure?' } %>
    </td>
  </tr></tbody></table>
<br>
<%= link_to 'New product', new_product_path %>
```

编辑商品信息和添加商品信息关于 action 的链接通常都使用 GET 请求方法，所以 `link_to` 就刚好适合。但是删除商品信息的请求要使用 HTTP DELETE 请求，所以使用 `link_to` 时要添加 `method: :delete` 参数。

### 增加其他的 Action

Rails 资源会提供一组初始的 action，但你肯定不能止步于此。在 172 页，我们添加了一个接口，用于获取购物用户的名单。通过 Rails 完成此功能时就需要调用 `resources` 的扩展。

```ruby
Depot::Application.routes.draw do
  resources :products do
    get :who_bought, on: :member
  end
end
```

配置的语法直白易懂，它表示我们想添加一个新的 action 叫做 `who_bought`，并通过 HTTP GET 请求，它对于商品集合中的每个用户都可用。

如果不是指定 `:member` 而是 `:collection`，路由将应用于整个集合。这种方式通常用于限定范围，比如商品已经清空或者不再继续生产。

### 内嵌资源

通常资源本身已经包含了其他的资源集合。比如，允许人们复查商品时。每次复查都可以作为一个资源，而且复查的资源集合可能与商品资源为关联关系。

Rails 提供了另一种更加方便和直观的方式声明该情况下的路由类型。

```ruby
resources :products do
  resources :reviews
end
```

这定义了一组顶级的商品路由，并且可以额外创建一组关于复查的子路由。因为复查资源在商品 block 内部声明，所以复查资源必须由商品资源认证。也就是说复查的访问路径必须以标准的商品路径为前缀。如果要获取 ID 为 99 的商品下的 ID 为 4 的复查信息就需要通过 /products/99/reviews/4 地址。

/products/:product_id/reviews/:id 的名称方法是 product_review，而不是 review。这种命名方式可以简洁地反应资源的内嵌关系。

通常情况下使用 `rake routes` 命令便可以查看配置生成的所有路由。

### 路由 concern

目前为止我们已经了解了一小部分 resources。在一个大型系统中，对于对象类型来说 `review` 也是合适的，不过使用 `who_bought` 也可以。相比重复编写每个资源的命令，可以考虑通过 *concerns* 重构提取通用的行为。

```ruby
conern :reviewable do
  resources :reviews
end

resources :products, concern: :reviewable
resources :users, concern: :reviewable
```

此处 products 资源的定义与前一节中的定义等价。

### 浅路由嵌套

无论何时资源嵌套都会产生繁复的 URL，不过浅路由嵌套可以解决此问题。

```ruby
resources :products, shallow: true do
  resources :reviews
end
```

上述配置将产生下列路由：

```text
/products/1         => prudct_path(1)
/products/1/reviews => product_reviews_index_path(1)
/reviews/2          => reviews_path(2)
```

试试通过 `rake routes` 命令查看完整信息。

### 选择数据表达方式

REST 体系的其中一个目的便是将数据与表现方式解耦。如果用户通过 /products 获取商品，但需要使用 HTML 进行更佳的展示。如果另一个应用也访问这个路径，它肯定更加需要对代码友好的格式（YAML，JSON，XML 等）。

我们已经看到过 Rails 可以在 `respond_to` block 中处理 HTTP Accept 头。但是也没有想象的那么简单（有时确实比较普通）。为了处理相关设置，Rails 允许你将响应的格式作为 URL 的一部分进行传递。之前你已经看过，Rails 在路由定义中以 `:format` 字段处理此配置。当你向路由中的 `:format` 属性设置将要返回的文件的相应 MIME 类型即可实现。

```text
GET /products(.:format) {:action=>"index", :controller=>"products"}
```

由于路由定义中的一段是以分隔符判定，所以 `:format` 会被视为其他字段。而且我们提供的默认值是 `nil`，所以它也是一个可选填的参数。

当完成准备工作后，我们便可以在 `respond_to()` block 中选择与请求格式相应的响应格式。

```ruby
def show
  respond_to do |format|
    format.html
    format.xml { render xml: @product.to_xml }
    format.yaml { render text: @product.to_yaml }
  end
end
```

根据提供的代码，/store/show/1 或 /store/show/1.html 都将返回 HTML 内容，而 /store/show/1.xml 将返回 XML 格式结果，/store/show/1.yaml 将返回 YAML 类型结果。当然，你也可以将格式作为 HTTP 请求参数传递。

`GET HTTP://pragprog.com/store/show/123?format=xml`

由 `resources` 定义的路由默认都开启了此功能。

尽管在同一个 controller 的 action 中返回不同响应类型的结果十分吸引人，但在真实情况中却非常棘手。特别是要处理错误时将变得困难。虽然当出现错误时重定向至表单是可接受的，也就是向用户展示 flash 信息，不过在处理 XML 格式时就需要调整为另外的策略。所以将所有流程都打包在一个 controller 中处理时要三思。

当基于 Rails 的资源型路由开发应用会十分简便。许多人坚称这更加简化了应用中的代码。但它也有不适宜的场景，如果你暂时无法找到使它正常运行的方式就不要强行强行使用它。不过你可以考虑将不同的方法混合使用，将一些 controller 基于资源，另一些 controller 基于 action。有一些 controller 甚至可以是基于额外 action 的资源。

## 请求过程

在前一节中，我们了解了 Action Dispatch 如何将请求导航至应用指定的代码中。现在让我们看看代码内部发生了什么？

### Action 方法

当一个 controller 对象处理请求时，它将查找与请求的 action 相同的公共实例方法。如果它找到一个相应的方法，该方法将被调用。如果没有找到相应方法，controller 实现的 `method_missing()` 方法将被调用，并将 action 名字作为第一个参数，空的参数列表作为第二个参数。如果没有方法可以被调用，controller 会查找当前 controller 和 action 结束时的模板。如果找到模板，它将被直接渲染。如果所有的东西都没有找到，`AbstractController::ActionNotFound` 错误将被报告。

### Controller 环境

controller 是为 action 准备的环境（其实展开来讲也是为调用的 view 准备的环境）。许多提供给方法直接访问的信息都包含在 URL 请求中。

action_name: 当前处理的 action 名称

cookie: cookie 是与请求相关联。当响应被返回时会将数值设置到浏览器中存储 cookie 的对象中。Rails 需要基于 cookie 才能支持 session。我们会在 331 页讨论 session。

headers: 在响应中使用的 HTTP 头哈希数据。默认情况下，Cache-Control 值为 no-cache。也许对于某些特殊的应用你会希望将 Content-Type 设置为其他值。要注意的是，不要直接在头中设置 cookie 值，而要用 cookie API 处理。

params: 包含请求参数的类哈希对象（也会有在路由过程中产生的伪参数）。由于它是类哈希对象，所以你可以通过标识或字符串定位它，比如 `params[:id]` 和 `parmas['id']` 将返回相同的结果。Rails 应用习惯使用标识方式。

request: 输入的请求对象。它包含下列属性：

  - request_method 返回请求方法，结果为 :delete、:get、:head、:post 或 :put 的其中一种。

  - method 返回与 `request_method` 结果相同的值，除了 `:head` 之外，作为替换它将返回 `:get`，因为从应用的 view 角度出发这两种表述是一致的。

  - delete?，get?，head?，post? 和 put? 将基于请求方法返回 `true` 或 `false`。

  - xml_http_request? 和 xhr? 在请求是由 Ajax 辅助方法发起时为 `true`。注意此参数与 `method` 参数是独立的。

  - url()，将返回请求使用的 URL。

  - protocol()，port()，path() 和 query_string()，将返回请求 URL 的各个部分，一般基于 protocol://host:port/path?query_string 这种模式。

  - domain()，将返回请求域名的最后两个部分。

  - host_with_port()，将返回请求的 `host:port` 字符串。

  - post_string()，如果端口不是默认端口（HTTP 就是 80，HTTPS 就是 443）将返回 `:port` 字符串。

  - ssl?()，如果是 SSL 请求将返回 `true`，换言之请求是遵照 HTTPS 协议。

  - remote_ip()，将返回远程 IP 地址字符串。如果客户端使用了代理将返回不止一个地址。

  - env()，表示请求的环境。你可以通过这个方法获得浏览器的配置数据，比如：`request.env['HTTP_ACCEPT_LANGUAGE']`

  - accepts()，将返回一个 `Mime::Type` 对象数组，它表示 Accept 头的 MIME 类型。

  - format()，将返回基于 Accept 头数值计算的结果，`Mime::HTML` 是它的备选值。

  - content_type()，将返回请求的 MIME 类型。对于 `put` 和 `post` 请求比较有用。

  - headers()，将返回完整的一组 HTTP 头。

  - body()，将请求体作为 I/O 流返回。

  - content_length()，返回请求体中的字节数。

  Rails 通过 Rakc gem 提供这些功能。更多细节可以查看 `Rack::Request` 的文档。

response: response 对象，在处理请求时填充。通常此对象都是由 Rails 管理。当我们在 337 页学习回调时将会看到，有时我们需要在特别的流程中处理其内容数据。

session: 一个表示当前 session 数据的类哈希对象。我们会在 331 页讲解。

除此之外，`logger` 也可以在 Action Pack 中使用。

### 向用户发送响应

controller 工作内容的一部分便是向用户发送响应。关于响应有四种常用方法：

  - 最常用的方法是渲染模板。在 MVC 的范例中模板就是 view，它将接收来自 controller 的信息，并向浏览器生成一个响应。

  - controller 也可以不调用 view 直接向浏览器返回字符串。虽然比较生硬，但是可以用来向浏览器发送错误提示。

  - controller 可以不向浏览器返回任何东西。有时需要通过这种方式向 Ajax 请求返回响应。但是在所有的示例中，controller 将返回一组 HTTP 头，因为一些种类的响应需要这些内容。

  - controller 也会返回其他类型的数据给客户端（是除了 HTML 之外的类型）。典型例子就是下载文件（可能是 PDF 文件也可能是其他文件）。

controller 处理的每个请求都会向用户进行明确的响应。也就是说，在每个请求处理中只调用一次 `render()`、`redirect_to()` 或 `send_xxx()` 方法。（如果进行多次渲染将会抛出 `DoubleRenderError`）。

因为 controller 必须进行一次明确的响应，所有在完成对请求的处理前它将检查响应是否已经生成。如果没有生成，controller 将在 controller 和 action 之后查找相应名字的模板并自动渲染此模板。这是产生渲染的最常用方式。你可能已经注意到在购物车的多数 action 中都没有明确需要渲染任何东西。取而代之的是 action 方法会设置 view 的上下文并返回。当 controller 无渲染情况出现时需要注意，它将会调用合适的模板进行渲染。

你可以拥有多个同名的模板，但它们的扩展名必须区别开（比如 `.html.erb`，`.xml.builder` 和 `.js.coffee` 扩展名）。如果在渲染请求中你没有指定扩展名，Rails 默认指定为 `html.erb`。

### 渲染模板

模板就是定义了应用响应内容的文件。Rails 支持三种模板类型，分别是 erb 用于嵌套 Ruby 代码（通常与 HTML 结合使用），builder 使用更加程序化的方式构建 XML 内容，还有 RJS 用于生成 JavaScript。我们会在 341 页开始讨论这些文件的内容。

方便起见，controller 中 action 的模板都归置在 app/views/controller/action.type.xxx （ type 表示文件类型，通常是 html，atom 或 js，xxx 是 erb，builder，coffee 或 scss 中的一种）路径中，路径中的 controller 和 action 与处理请求的 controller action 对应。路径中的 app/views 部分是默认的。可以通过配置重写此部分的路径：

`ActionController.prepend_view_path dir_path`

`render()` 方法是 Rails 渲染的核心步骤。它接收哈希参数，这些参数会告知渲染什么以及如何渲染。

如果要在 controller 中编写代码就如下所示：

```ruby
# DO NOT DO THIS
def update
  @user = User.find(params[:id])
  if @user.update(user_params)
    render action: show
  end
  render template: "fix_user_errors"
end
```

代码中非常自然地调用了 `render`（也可以 是 `redirect_to`）然后结束了 action 的流程。这不是正常的例子，因为上面的代码在 `update` 执行成功后将会报告错误（因为 `render` 被调用了两次）。

接着看看在 controller 中用到的渲染参数（关于 view 中渲染的知识会另外在 363 页学习）：

**render()**

对于未填写参数的情况，`render()` 方法将渲染当前 controller 当前 action 的默认模板。下面的代码将渲染模板 app/views/blog/index.html.erb：

```ruby
class BlogController < ApplicationController
  def index
    render
  end
end
```

下面的代码也是一样的结果（如果 action 没有调用渲染时 controller 将调用默认行为）：

```ruby
class BlogController < ApplicationController
  def index
  end
end
```

还有下面这种情况（如果 action 方法未定义 controller 将直接调用模板）：

```ruby
class BlogController < ApplicationController
end
```

**render(text: string)**

表示向客户端传递指定的字符串。不会有模板被解析或额外的 HTML 被执行。

```ruby
class HappyController < ApplicationController
  def index
    render(text: "Hello there!")
  end
end
```

**render(inline: string, [ type: "erb"|"builder"|"coffee"|"scss" ], [ locals: hash ])**

按指定类型方式解析传递的字符串，并将渲染结果返回客户端。你可以使用 `:locals` 哈希数据设置模板中的局部变量。

如果应用在开发模式中运行下面的代码会向 controller 添加 `method_missing()` 方法。如果 controller 中的无效 action 被调用，将通过内联模板的方式展示 action 名字以及格式化请求参数版本。

```ruby
class SomeController < ApplicationController
  if RAILS_ENV == "development"
    def method_missing(name, *args)
      render(inline: %{
        <h2>Unknown action: #{name}</h2>
        Here are the request parameters:<br/>
        <%= debug(params) %> })
    end
  end
end
```

**render(action: action_name)**

渲染 controller 中指定 action 的模板。有时人们在需要重定向时会在 `render()` 中使用 `:action` 格式。我们会在 327 页讨论为什么这样是个坏主意。

```ruby
def display_cart
  if @cart.empty?
    render(action: :index)
  else
    # ...
  end
end
```

注意调用 `render(:action)` 时并没有调用 action 方法：它将直接展示模板。如果模板中需要实例参数，这些实例参数由调用 `render()` 的方法提供。

让我们再回顾一下这个知识点，因为初学者非常容易在此处犯错，`render(:action...)` 并不是调用 action 方法，它只是直接渲染了指定 action 的默认模板。

**render(template: name, [locals: hash])**

渲染模板并且将结果传递回客户端。`:template` 必须包含 controller 和 action 部分，并用斜杠隔开。下面的代码将渲染 app/views/blog/short_list 模板：

```ruby
class BlogController < ApplicationController
  def index
    render(template: "blog/short_list")
  end
end
```

**render(file: path)**

渲染应用外部的 view（可能是一个与其他 Rails 应用共享的模板）。默认情况下，被渲染的文件不使用当前的布局。不过可以通过 `layout: true` 的设置重置。

**render(partial: name, ...)**

渲染 partial 模板。我们会在 363 页深入探讨 partial 模板。

**render(nothing: true)**

什么都不返回，只向浏览器返回一个空的响应体。

**render(xml: stuff)**

将 stuff 作为文本呈现，强制将文本类型设置为 `application/xml`。

**render(json: stuff, [callback: hash])**

将 stuff 作为 JSON 呈现，并使文本类型为 `application/json`。结果将由指定的 `:callback` 回调函数包装。

**render(:update) do |page| ... end**

将 block 作为 RJS 模板渲染，将传递至页面对象。

```ruby
render(:update) do |page|
  page[:cart].replace_html partial: 'cart', object: @cart
  page[:cart].visual_effect :blind_down if @cart.total_items = 1
end
```

所有形式的 `render()` 方法都接受 `:status`、`:layout` 和 `:content_type` 参数。`:status` 参数提供用于响应 HTTP 头的状态值。默认情况下是 [200 OK]。不使用 `render()` 而使用重定向时是 3xx 的状态值，重定向时需使用 `redirect()`。

`:layout` 参数决定渲染结果是否使用布局。（我们已经在 96 页了解过布局，在 358 页将更深入地学习模板）。如果参数是 `false`，将不会应用布局。如果设置数值为 `nil` 或 `true`，则只有与当前 action 关联的布局才会被应用。如果 `:layout` 参数值是字符串，它将作为用于渲染的布局名字。当 `:nothing` 参数被设置时布局将不会被应用。

`:content_type` 设置的值将作为 HTTP 头的 Content-Type 的数值传递给浏览器。

有时获取传递给浏览器的字符串是有用的。`render_to_string()` 方法可接受 `render()` 类似的参数，但返回的渲染结果是字符串，渲染结果并不是存储于响应对象，如果你没有采取其他步骤将不会发送给用户。

调用 `render_to_string` 并不会被作为一个真正的渲染器承认。你可以稍后调用 `render` 方法而不用担心发生 `DoubleRender` 错误。

### 传递文件及其他数据

我们已经学习到了渲染模板并在 controller 中传递字符串。响应的第三种类型就是向客户端发送数据（典型例子就是文件内容）。

## 跨请求的对象及操作

### Rails Sessions

### Session Storage

### 对比 Session Storage 选项

### Session 到期及清除

### Flash：Action 间的交流方式

### 回调

#### 前置和后置回调

#### 回调的继承

## 总结

****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
