我们已经学习过路由组件如何操作 controller 以及 controller 如何选择 action 的。然后我们还学习了 controller 和 action 是如何确定向用户渲染的内容。通常渲染的操作都出现在 action 结尾。本章将围绕这个问题展开，Action View 包括了所有用于渲染模板的工具，比如较常用的向用户渲染 HTML、XML 或 JavaScript 等。根据此组件名称可知，Action View 是 MVC 中的 view 部分。

在本章中，我们要从模板开始讲起，Rails 为其提供了许多参数。接着要学习为用户提供的输入方式：表单、文件上传和链接。最后学习使用辅助方法、布局和 partial 简化运维工作。

## 使用模板

你在编写 view 的时候其实是在编写模板，到时将根据模板展开生成结果。要了解模板如何运作，必须先了解三块知识。

  - 模板路径

  - 模板运行环境

  - 模板中的内容

### 模板路径

`render()` 方法期望在 app/views 路径中找到模板。在文件夹下，为每个 controller 都准备了相应的子文件夹使维护十分方便。实际例子就是 Depot 应用中的 products 和 store controller。最终你会在 app/views/products 和 app/view/store 中找到模板。每个路径下都包含了相应 controller 的 action 命名的模板。

也有些模板并不是以 action 名字命名。你可以在 controller 中通过下列的调用方式渲染指定模板：

```ruby
render(action: 'fake_action_name')
render(template: 'controller/name')
render(file: 'dir/template')
```

最后一种渲染方式可以处理文件系统中任意路径中的模板。如果你打算在多个应用中共用模板它将是最佳选择。

### 模板环境

模板中是代码和文本的混合体。模板中的代码可以处理响应中的动态内容。这些代码运行于由 controller 创立并提供可访问信息的环境中。

  - controller 中的所有实例变量都可以应用于模板中。这也是 action 与模板交互的方式。

  - controller 对象的 flash、headers、logger、params、request、response 和 session 都可以在 view 中访问。除了 flash 之外其他几项 view 并不能直接操作，因为它们处理的响应结果还遗留于 controller 中。不过在排查错误时它们十分有用。例如，下列的 `html.erb` 模板通过 `debug()` 方法展示 session 的内容、参数的细节和当前的响应：

  ```html
  <h4>Session</h4> <%= debug(session) %>
  <h4>Params</h4> <%= debug(params) %>
  <h4>Response</h4> <%= debug(response) %>
  ```

  - 当前 controller 对象是通过属性名称 `controller` 获取。它允许模板调用任何 controller 中的公共方法（包括 `ActionController::Base` 中的方法）。

  - 模板的基础路径是存储在 `base_path` 属性中。

### 模板中的内容

Rails 创造性地支持四种类型的模板。

  - 使用 Builder 库构建 XML 响应模板。我们会在 393 页讨论 Builder 的相关知识。

  - CoffeeeScript 模板用于创建 JavaScript，它可以改变浏览器中内容的表现和行为。

  - ERB 模板是内容与嵌入 Ruby 代码的混合体。它通常用来生成 HTML 页面。我们会在 395 页继续讨论 ERB。

  - SCSS 模板用于创建 CSS 样式表，它可以控制浏览器内容的展现形式。

虽然有如此多类型的模板，但最常用的还是 ERB。实际上，在 Depot 的开发中已经广泛地应用过 ERB 模板了。

本章接下来的内容主要关注输出。在 309 页，我们再关注输入操作。在设计良好的应用中，输入输出有很强的关联性，我们输出的内容包括表单、链接和导航按钮，以此引导终端用户处理下一步的输入。此时你可能已经开始期盼，Rails 会向我们提供大量深思熟虑的辅助方法。

## 生成表单

HTML 提供了许多元素、属性以及用于收集输入的属性值。虽然可以在模板中硬编码，但我们并不需要这样做。

在本节中，我们要学习 Rails 提供用于帮助我们处理流程的服务方法。在 351 页，我们会展示如何自定义辅助方法。

HTML 提供了许多方法收集表单数据。一些更常见的方法在下图中展示。要注意表单本身并不代表典型用法，通常我们只是使用其中的一部分方法收集数据。

![Some of the common ways to enter data into forms](https://i.loli.net/2021/02/06/yTZNgMAelcH7S1u.png)

让我们看看生成表单的模板：

```html
<%= form_for(:model) do |form| %>
  <p>
    <%= form.label :input %>
    <%= form.text_field :input, :formplaceholder => 'Enter text here...' %>
  </p>
  <p>
    <%= form.label :appddress, :style => 'float: left' %>
    <%= form.text_area :address, :rows => 3, :cols => 40 %>
  </p>
  <p>
    <%= form.label :color %>:
    <%= form.radio_button :color, 'red' %>
    <%= form.label :red %>
    <%= form.radio_button :color, 'yellow' %>
    <%= form.label :yellow %>
    <%=label form.radio_button :color, 'green' %>
    <%= form.label :green %>
  </p>
  <p>
    <%= form.label 'condiment' %>:
    <%= form.check_box :ketchup %>
    <%= form.label :ketchup %>
    <%= form.check_box :mustard %>
    <%= form.label :mustard %>
    <%= form.check_box :mayonnaise %>
    <%=check_box form.label :mayonnaise %>
  </p>
  <p>
    <%= form.label :priority %>:
    <%= form.select :priority, (1..10) %>
  </p>
  <p>
    <%= form.label :start %>:
    <%= form.date_select :start %>
  </p>
  <p>
    <%= form.labellabel :alarm %>:
    <%= form.time_select :alarm %>
  </p>
<% end %>
```

在模板中，你会看到许多 label，比如在第 3 行就有。通过 label 可以在输入框前展示关联的文本。如果没有明确定义的话，label 的文本默认使用属性名。

当使用 `text_field()` 和 `text_area()` 辅助方法时可以收集单行和多行输入框数据（第 4 行和第 8 行是典型例子）。你也可以指定 `placeholder`，当用户没有输入数据时在输入框中将显示 `placeholder` 数据。并不是所有的浏览器都支持这种方法，不支持的浏览器只会显示一个空输入框。当出现完全降级时，并不需要你设计最小公分母，因为我们会从所看到的方法中获益。

placeholder 是许多 HTML5 提供的微小但美观实用的特性之一。即使用户的浏览器尚未安装但 Rails 已经准备妥当。你可以通过 `search_field()`、`telephone_field()`、`url_field()`、`email_field()`、`number_field()` 和 `range_field()` 辅助方法提示指定的输入框类型。浏览器是如何使不同的信息发挥作用的？根据不同的浏览器显示同一种元素时会产生些许差异。比如，Mac 中的 Safari 会将搜索框显示为圆角，并且会添加符号 x 用于清除输入的数据。还有些会提供额外的验证。比如，Opera 会在提交信息前先验证 URL 属性。iPad 在输入邮箱地址时提前预备好 @ 符。

尽管这些方法的差异是浏览器导致的，但如果没有额外支持的情况下它们将按原始形态展示，也就是不加任何修饰的输入框。再说一次，不作为便无所得。如果你打算显示一个邮箱地址的输入框，便不要单纯使用 `text_field()`，而首先应该考虑使用 `email_field()`。

12、22 和 32 行通过三种不同的方式提供了约束条件。尽管不同的浏览器显示会有差异，但这种方式是跨浏览器时的最佳选择。`select()` 特别灵活，它基于简单的 `Enumeration` 显示，也就是一组配对的名字及数据，或者使用 `Hash`。许多表单的 option 方法都可以通过不同的数据源生成列表，包括数据库这种数据源。

最后 37 行和 42 行分别展示了关于日期和时间的提示。正如你所期望的，Rails 在此处也提供了许多选项。

`hidden_field()` 和 `password_field()` 并没有在上述例子中展示。隐藏的输入框将一直不显示，但其中的数据依然会传回服务器。这对于在 session 中存储的临时数据比较有用，通过这种方式便可以在两个请求间传递数据。密码输入框也显示的，但输入的字符会被隐藏。

这些方法已经能够满足一个初学者的需要。如果你发现自己需要的功能当前方法无法满足时，可以查找相应的辅助方法，或者使用 gem。最后的起步指导是 Rails 指南。

同时，让我们探究一番表单数据的提交流程。

## 表单流程

在下图中我们可以看到多个 model 的属性通过 controller 传递至 view 中，直到 HTML 页面中，最后再回到 model。model 对象也有 `name`、`country` 和 `password` 这些属性。模板可以通过辅助方法构建 HTML 表单，使用户能够编辑 model 中的数据。要注意表单字段的命名方式。比如，`country` 属性匹配 HTML 中命名为 `user[country]` 的输入域。

![Models, controller, and views work together](https://i.loli.net/2021/02/06/aCdwhPmSeiv7Xrs.png)

当用户提交表单时，原生的 POST 数据会传送给我们的应用。Rails 将从表单中提取字段并构建 `params` 哈希对象。简单些的数据（比如 `id` 字段，会由来自表单 action 的路由提取）是直接存储在哈希中。但如果参数名称被中括号包裹，Rails 会认为它是结构化数据中的一部分并通过构建哈希对象处理它。在哈希中，中括号里的字符串表示键。如果参数名出现在多个中括号中就重复此步骤。

| Form Parameters          | Params                                |
|--------------------------|---------------------------------------|
| id=123                   | { id: "123" }                         |
| user[name]=Dave          | { user: { name: "Dave" }}             |
| user[address][city]=Wien | { user: { address: { city: "Wien" }}} |

在流程整体的最后，model 对象会从哈希对象中获取新的属性值，用代码如下表示：

`user.update(user_params)`

Rails 还进行了更加深入的集成。看看前面图像中的 `.html.erb` 文件，我们可以看见模板使用一组辅助方法创建了 HTML 表单，比如 `form_for()` 和 `text_field()` 方法。

在继续之前，`params` 还会用于非简单文本的场景。比如上传文件，我们会在接下来学习。

## Rails 应用中提交文件

## 使用辅助方法

### 自定义辅助方法

### 格式化及链接辅助方法

### 链接至其他页面和资源

## 使用布局和 Partial 减少维护

### 布局

### 定位布局文件

### Partial 页面模板

### Partial 和集合

### 分享模板

### Partial 和 Controller

## 总结

****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
