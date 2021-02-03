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

### 内嵌资源

### 路由 concern

### 浅析路由嵌套

### 选择数据表达方式

## 请求过程

### Action 方法

### Controller 环境

### 渲染模板

### 传递文件及其他数据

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
