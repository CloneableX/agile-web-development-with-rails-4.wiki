Active Record 是由 Rails 提供的对象关系映射（ORM）层，也是实现 Rails 应用中 model 的一部分。

在本章中，我们将构建在 Depot 应用中数据及字符的映射。接着，我们将了解通过 Active Record 管理表关系的知识，也会学习创建、读取、更新和删除操作的过程（也就是通常说的 CRUD 方法）。最后，我们还将深入学习 Active Record 对象的生命周期（包括回调和事务）。

## 定义数据

在 Depot 中，除了 Order 之外我们还定义了其他 model。订单 model 包含一些属性，比如字符串类型的 email 地址。在我们定义的属性之外，Rails 还提供了 id 属性，它包含了数据的主键。当然，除此之外 Rails 还提供了几个额外属性，主要用于记录数据被创建和最后更新的时间。Rails 也支持 model 间的关联关系，比如订单与购买商品间的关系。

除了上述提到的特性之外，Rails 还为 model 提供了许多功能，接下来让我们逐个学习。

### 规划表和字段

每个 `ActiveRecord::Base` 的子类都表示一个独立的数据库表，比如 Order 类。Active Record 默认表名为相应类名的复数形式，如果类名由多个单词组成，默认情况下表名由被下划线分隔的多个单词组成。

| Classname | Table Name   |
|-----------|--------------|
| Order     | orders       |
| TaxAgency | tax_agencies |
| Batch     | batches      |
| Diagnosis | diagnoses    |
| LineItem  | line_items   |
| Person    | people       |
| Datum     | data         |
| Quantity  | quantities   |

这些规则都表达了 Rails 的哲学，类名应该为单数形式，而表名应该为相应的复数形式。

尽管 Rails 可以处理许多不规则复数，但偶尔还是有意外情况。如果你遭遇了类似情况，可以通过在相应映射文件中添加复数与单数单词的对照解决。

```ruby
# config/initializers/inflections.rb

# Be sure to restart your server when you modify this file.

# Add new inflection rules using the following format. Inflections
# are locale specific, and you may define rules for as many different
# locales as you wish. All of these examples are active by default:
# ActiveSupport::Inflector.inflections(:en) do |inflect|
#   inflect.plural /^(ox)$/i, '\1en'
#   inflect.singular /^(ox)en/i, '\1'
#   inflect.irregular 'person', 'people'
#   inflect.uncountable %w( fish sheep )
# end

# These inflection rules are supported but not enabled by default:
# ActiveSupport::Inflector.inflections(:en) do |inflect|
#   inflect.acronym 'RESTful'
# end

ActiveSupport::Inflector.inflections do |inflect|
  inflect.irregular 'tax', 'taxes'
end
```

如果有遗留系统的表需要处理，或者你并不喜欢 Rails 提供的默认方式，可以通过向指定类提供对应的表名自己控制。

```ruby
class Sheep < ActiveRecord::Base
  self.table_name = "sheep"
end
```

> **David 提问：表字段又在哪里呢？**
>
> 基于数据库管理员（DBA）与开发人员是两个分离角色的思想，所以对代码和 schema 之间也进行了严格的隔离。Active Record 模糊了这种区别，再没有其他地方比 model 缺少属性定义更加明显了。
>
> 不过不需要担心，实践表明无论是查看数据库或者分离的 XML 映射文件，亦或者 model 中的属性其实并没有分别。这种合成视图与 MVC 模式中的分隔十分相似，只是发生在不同的尺度上而已。
>
> 一旦适应了将 schema 视作 model 定义的一部分时，你将理解遵循 DRY 所带来的收益。当你需要向 model 添加一个属性时，只要创建新 migration 然后重新加载应用即可。
>
> 将构建步骤从 schema 剥离是使余下代码更加敏捷的演进。这样可以使创建一个小型 schema，按需要继承及修改都更加容易。

Active Record 类的实例表示数据库表中的数据，而对象中的属性与表的列相对应。你可能已经注意到，Order 类并没有提及 orders 表中的任何列，这都是由于 Active Record 决定在运行时处理相关内容。Active Record 在将 schema 注入数据库时才反射配置表示相应表的类。

在 Depot 中，orders 表由下列 migration 定义：

```ruby
# db/migrate/20201218093951_create_orders.rb

class CreateOrders < ActiveRecord::Migration
  def change
    create_table :orders do |t|
      t.string :name
      t.text :address
      t.string :email
      t.string :pay_type

      t.timestamps null: false
    end
  end
end
```

让我们通过 `rails console` 命令操作 model。首先，当然是获取列名列表。

```shell
rails console
Order.column_names
```

接着，再获取 pay_type 列的详情。

```shell
Order.columns_hash["pay_type"]
```

注意 Active Record 已经收集了相当多的 pay_type 列信息。通过信息我们可以了解到，该字段是最多 255 字符的字符串，并没有默认值，而且它并不是主键，有可能存在空值。当首次使用 Order 类时 Rails 会通过底层的数据库获得相应信息。

一般情况下，Active Record 实例的属性与数据库表了数据相吻合。例如，orders 表可能存在下列数据：

```shell
sqlite3 -line db/development.sqlite3 "select * from orders limit 1"
```

如果获取此数据转换为 Active Record 对象，此对象将拥有七个属性。id 属性将是数字 1，name 属性是字符串「Dave Thomas」等等。

我们通过访问方法获取相应属性的值。当 Rails 通过 schema 反射生成 model 对象时，也会自动为它创建属性访问和更新方法。

```ruby
o = Order.find(1)
puts o.name            #=> "Dave Thomas"
o.name = "Fred Smith"  # set the name
```

只是设置属性值并不会最影响数据库数据，我们还需要将对象的变动进行存储才会产生最影响。

属性读取方法返回的值是由 Active Record 转换为适当的 Ruby 类型（比如，如果数据库字段为时间戳，对应将返回 Time 对象）。如果希望获取原生的属性值，可以在名称前添加 `_before_type_cast` 获取，如下代码展示：

```ruby
product.price_before_type_cast      #=> 34.95, a float
product.updated_at_before_type_cast #=> "2013-02-13 10:13:14"
```

如果是 model 的内部代码，可以通过 `read_attribute()` 和 `write_attribute()` 私有方法，此方法需要将属性名作为参数。

在下表中，我们将看到 SQL 类型与其 Ruby 类型的对应关系。Decimal 和 Boolean 字段有一些棘手。

| SQL Type              | Ruby Class |
|-----------------------|------------|
| int, integer          | Fixnum     |
| float, double         | Float      |
| decimal, numeric      | BigDecimal |
| char, varchar, string | String     |
| interval, date        | Date       |
| datetime, time        | Time       |
| clob, blob, text      | String     |
| boolean               | See text   |

按道理 Decimal 应该与 Fixnum 对象对应，然而它却对应了 BigDecimal 对象，这是为了确保小数位不会丢失。

在 Boolean 的示例中，为了方便表示，方法尾部一般都跟随问号。

```ruby
user = User.find_by(name: "Dave")
if user.superuser?
  grant_privileges
end
```

除了这些由我们定义的字段外，Rails 也自动提供了一些其他的属性，其中有些属性有着特殊的意义。

### 由 Active Record 提供的其他字段

有一些列名对 Active Record 格外重要，这里有一些总结：

create_at, create_on, updated_at, updated_on
  当数据被创建或更新时这些列会自动记录创建时间或最后更新时间。不过需要确认底层数据库字段支持 date、datetime 或 string 类型。Rails 习惯用 `_on` 后缀的字段表示日期，而 `_at` 后缀的字段表示时间。

id
  默认情况下这是表主键字段名。

xxx_id
  默认情况下此字段表示外键名称，xxx 为外键关联的表名。

xxx_count
  此字段为子表 xxx 维护了一个计数器缓存。

使用其他插件时也可能会产生额外的字段，比如 `acts_as_list`。

主键与外键都是数据库操作中的重要角色，值得为其用其他章节进行讲解。

## 定位及关联数据记录

在 Depot 中，LineItems 与其他三个 model 都有直接的关联，分别是 Cart、Order 和 Product，除此之外 model 之间也可以建立间接关系，Orders 与 Products 就是通过 LineItems 形成的间接联系。

这些关系都可以通过 ID 形成关联。

### 区分数据记录

Active Record 类与数据库中的表相对应，类的实例与表中的具体某条数据对应。比如，调用 `Order.find(1)` 将返回 Order 类的实例，它将包含主键为 1 的数据。

如果你为 Rails 应用创建了一个新 schema，根据正常流程 Rails 将向所有的表都添加 id 主键。但如果你是处理已经存在的 schema 时，Active Record 提供了简单的方法对表的主键名称进行覆盖。

例如，有一个遗留系统中 books 表是使用 ISBN 作为主键。如下就可以在 Active Record 的 model 中指定主键：

```ruby
class LegacyBook < ActiveRecord::Base
  self.primary_key = "isbn"
end
```

通常 Active Record 会更加关注为我们添加至数据库中的数据添加主键值，一般是增长的整型数据（也可能是一些序列）。不过，如果我们覆盖了主键名，也就需要在存储数据前为其主键设置唯一值。或许你会感到惊讶，我们依然通过设置 id 属性值来做到这一点。就像 Active Record 关注的一样，总是用名为 id 的属性作为主键，而 `primary_key=` 会声明用于表中的列名。下面的代码中，即使数据库的主键是 isbn，我们依然使用 id 属性：

```ruby
book = LegacyBook.new
book.id = "0-12345-6789"
book.title = "My Great American Novel"
book.save
#...
book = LegacyBook.find("0-12345-6789")
puts book.title   #=> "My Great American Novel"
p book.attributes #=> {"isbn"  => "0-12345-6789",
                       "title" => "My Great American Novel"}
```

生活总是让人困惑，model 对象的列只展示了 isbn 和 title，而 id 却没有出现。只有在设置主键值时才使用 id，其他时候都得使用真正的主键名。

model 对象也重定义了 Ruby 的 `id()` 和 `hash()` 方法，用于展示 model 主键。这也就意味着拥有有效 ID 的 model 对象将被用于 hash 主键。也就是说没有存储的 model 对象无法使用 hash 键值（因为未存储的对象不会拥有有效 ID）。

还有最后一点需要注意，如果两个 model 对象为相同类的实例，并且拥有一样的主键，Rails 将认为它们相等（也就是 == 成立），也就是说尚未存储的 model 对象即使属性不相同，但依然相等。如果你发现自己正在比较未存储的 model 对象时（这并不是一种常见的操作），应该要重写相应的 `==` 方法。

如同我们亲眼所见，ID 也在表达关系时扮演着重要角色。

### 指定 Model 之间的关系

Active Record 支持三种表之间的关联关系，分别是一对一、一对多和多对多。你可能在 model 中添加相应的声明表述相应关系，分别是 `has_one`、`has_many`、`belongs_to` 和 `has_and_belongs_to_many`。

#### 一对一关系

一对一关系（更多情况下被叫做一对零或一关系）是通过表中数据的存储外键，通过外键关联其他表的最多一条数据的情况。这种关系在订单和发票间会发生，通常情况下一个订单最多有一张发票。

![one to one](https://i.loli.net/2021/01/23/wjHYC2PL9sfmAaZ.png)

如图所示，在 Rails 应用中我们在 Order model 中添加了 `has_one` 声明，在 Invoice model 中添加了 `belongs_to` 声明。

图示中还展示了一个重要的规则，一般情况下拥有 `belongs_to` 声明的 model 对应表为拥有外键的一方。

#### 一对多关系

通过一对多关系可以处理集合对象。比如，一个订单可能含有多个购买商品。在数据库中，所有属于订单的购买商品数据都含有指向订单的外键。

![one to many](https://i.loli.net/2021/01/23/ikpoF7emMWfGO4L.png)

在 Active Record 中，父对象（也就是逻辑上包含集合对象的对象）通过 `has_many` 声明与子表的关系，而子表通过 `belongs_to` 指向父表。在上述例子中，LineItem 类 `belongs_to :order`，而 orders 表 `has_many :line_item`。

需要再次注意，因为购买商品数据包含外键，所以它拥有 `belongs_to` 声明。

#### 多对多关系

最后我们需要对商品进行分类。一件商品可以属于多个分类，一个分类也可以包含多个商品，这就是一个多对多的例子。每一方都可能包含另一方的数据集合。

![many to many](https://i.loli.net/2021/01/23/k4QJIMxUC9dqcSn.png)

在 Rails 中我们可以通过向相关的 model 都添加 `has_and_belongs_to_many` 声明表述这种关系。

多对多是一种对称关系，相互连接的表都通过 habtm 声明了它们之间的关系。

Rails 是通过中间表实现多对多关系的，中间表包含了连接两个目标表的外键。Active Record 默认将目标表名字按字母排序连接形成中间表名称。在上述例子中，我们将 categories 表与 products 表组合，所以 Active Record 将中间表取名为 categories_products。

我们也可以直接定义中间表名。在 Depot 中，Products 与 Carts 或 Orders 表结合形成 LineItems。自定义中间表的方式给了我们向其添加属性的能力，比如此例子中 LineItems 的 quantity 属性。

现在我们已经了解了关系数据定义的知识，你自然会希望能够访问数据库的数据，所以接下来我们将介绍相关知识。

## 创建、读取、更新及删除（CRUD）

无论是 SQLite 还是 MySQL 都是通过 Structure Query Language（SQL）访问数据库。Rails 会为你处理 SQL，但你也可以决定由自己处理。就如你所理解的一样，你完全可以编写 SQL 语句交由数据库执行。

如果你对 SQL 已经熟悉，阅读本节时你只需要注意 Rails 提供了哪些方式替换 SQL 语法，比如 `select`，`from`，`where`，`group by` 等等。如果你对 SQL 尚不熟悉，Rails 的优势可以让你暂缓对相关知识的了解，当你真正需要通过 SQL 访问数据库时再学习。

在本节中，我们将以 Depot 中的 Order model 作为例子讲解，然后通过 Active Record 方法完成创建、读取、更新和删除这四种基本的数据库操作。

### 创建新数据

Rails 通过类表现数据库的表，而使用对象表示一条数据，按照这种类比方式，想在表中创建一条数据时就需要按相应的类创建对象。只要调用 `Order.new()` 方法即可创建表示 orders 表的新数据，然后再将数据填充至对象的属性中（对应的就是数据库中的列）。最后再通过对象的 `save()` 方法将订单存储至数据库中，如果没有调用 `save()` 方法，订单数据只会存在于本地内存中。

```ruby
an_order = Order.new
an_order.name = "Dave Thomas"
an_order.email = "dave@example.com"
an_order.address = "123 Main St"
an_order.pay_type = "check"
an_order.save
```

Active Record 构造器可以接收 block。如果传递 block 作为参数，block 中可以填写创建订单时的数据。这种方式在你想创建和存储订单而不想创建相应的局部变量时十分有用。

```ruby
Order.new do |o|
  o.name = "Dave Thomas"
  #...
  o.save
end
```

最后 Active Record 构造器也接收 hash 属性值作为参数。每一对 hash 数据都表示将数据填充至 key 表示的属性，在将 HTML 表单存储至数据库时这种方式格外有效。

```ruby
an_order = Order.new(
  name: "Dave Thomas",
  email: "dave@example.com",
  address: "123 Main St",
  pay_type: "check")
an_order.save
```

需要注意的是，在上述所有例子中我们都没有为新建数据设置 id 属性的值。因为 Active Record 默认情况下会为主键设置唯一整型数值。随后我们可以通过属性值查找数据。

```ruby
an_order = Order.new
an_order.name = "Dave Thomas"
#...
an_order.save
puts "The ID of this order is #{an_order.id}"
```

`new()` 构造方法在内存中创建了一个新的 Order 对象，所以必须记住要将它存储至数据库。不过 Active Record 提供了一个更加方便的方法 `create()`，它会将 model 对象实例化并存储至数据库中。

```ruby
an_order = Order.create(
  name: "Dave Thomas",
  email: "dave@example.com",
  address: "123 Main St",
  pay_type: "check")
```

你也可以向 `create()` 方法传递成数组的 hash 值，此方法将会在数据库中创建多条数据，并返回相应的 model 对象数组。

```ruby
orders = Order.create([
  { name: "Dave Thomas",
    email: "dave@example.com",
    address: "123 Main St",
    pay_type: "check"
  },
  { name: "Andy Hunt",
    email: "andy@example.com",
    address: "456 Gentle Drive",
    pay_type: "po"
  }
])
```

`new()` 和 `create()` 方法接收 hash 数据的原因都是方便可以直接从表单数据构造 model 对象。

`@order = Order.new(order_params)`

如果你觉得上面这行代码看起来十分熟悉，那是因为你之前就见过它。在 Depot 的 orders_controller.rb 中它就曾出现过。

### 读取已存在的数据

如果想从数据库中读取关注的数据就需要向 Active Record 提供相应的条件，接着它就会返回符合相应条件的数据对象。

查找数据最简单的方法就是通过主键。每个 model 类都支持 `find()` 方法，它接收一个或多个主键参数。如果提供一个主键参数，方法会返回相应的一条数据对象（或者抛出 ActiveRecord::RecordNotFound 异常）。如果提供多个主键参数，`find()` 方法将返回符合条件的一组对象。要注意，在本示例中 RecordNotFound 异常会在提供的 ID 不存在时被抛出（所以如果方法没有抛出异常表示返回的数组长度与传递的主键数量一致）。

```ruby
an_order = Order.find(27)  # find the order with id == 27
# Get a list of product ids from a form, then
# find the associated Products
product_list = Product.find(params[:product_ids])
```

通常情况下除了基于主键获取数据的方式之外，你还会有通过其他条件查询的需求，而 Active Record 提供了其他方法供你通过更加复杂的条件查询。

### SQL 和 Active Record

举例说明一下 Active Record 如何转换 SQL，当我们向 `where()` 方法传递字符串作为条件时就相当于调用了 SQL 的 where 语法。比如，查找 Dave 的所有支付类型为 po 的订单，我们可以使用下列方式：

`pos = Order.where("name = 'Dave' and pay_type = 'po'")`

> **David 提问：抛出或不抛出异常？**
>
> 当你使用一个通过主键驱动的查询器时，你便可以查找到指定的数据，也就是说你期望它是存在的。`Person.find(5)` 就是关于 people 表的这种表达，也就是我们需要 ID 为 5 的数据。如果方法调用失败，也许 ID 为 5 的记录被删除，这就是一种异常情况。这种情况会交由异常处理，所以 Rails 将抛出 RecordNotFound 异常。
>
> 另一方面，查询器通过条件查找匹配的数据，所以 `Person.where(name: 'Dave').first` 等同于告诉数据库（可以将其看作黑盒）「给我第一个叫做 Dave 的人的数据」。这里展示的是另一种检索方式，我们不需要预先确定自己会获得一个结果，当前的结果集完全可能是空的。因此，当用于单个数据的查询器返回 nil，用于多条数据的查询器返回空数组都是十分正常的，它们并不会进行异常形式的回应。

返回结果将是包含所有条件的 ActiveRecord::Relation 对象数据，每一个对象都包含了一个 Order 对象。

如果查询条件已经被预定义的话更好，不过在客户名称被明确设置的情况下我们要如何处理它（或许数据来自 web 表单）？一种方式是将变量值替换至条件字符串中。

```ruby
# get the name from the form
name = params[:name]
# DON't DO THIS!!!
pos = Order.where("name= '#{name}' and pay_type = 'po'")
```

就如同注释建议的一样，这种方式并不好。为什么？因为它为 SQL 侵入攻击创造了条件，在 265 页生成的 Rails Guides 中有更加详细的描述。同理，我们可以认为将外部数据直接替换 SQL 语句条件相当于向外界直接暴露整个数据库。

相比之下，较安全的方式是通过动态 SQL 的方式让 Active Record 处理它。这样做是让 Active Record 创建适当的 SQL，对 SQL 侵入攻击免疫。让我们看看要如何处理。

如果我们向 `where()` 传递多个参数，Rails 会将第一个参数作为生成 SQL 的模板。在 SQL 中，我们可以嵌入占位符，它将在运行时被数据余下的数据替换。

指定占位符的一种方式是在 SQL 中插入问号。第一个问号由数组的第二个元素替换，下一个问号则由第三个元素替换等等。比如，我们按如下方式重写上述查询语句：

```ruby
name = params[:name]
pos = Order.where(["name= ? and pay_type= 'po'", name])
```

占位符也可以使用命名式的，通过将占位符替换为 `:name` 这种形式实现，不过这种方式需要提供相应的 hash 键值对实现。

```ruby
name = params[:name]
pay_type = params[:pay_type]
pos = Order.where("name = :name and pay_type = :pay_type",
                  pay_type: pay_type, name: name)
```

我们还可以更进一步。因为 params 本身就是一种高效的 hash，所以我们也可以将它完全作为参数传入。如果有一个表单是用于输入查询条件的，便可以直接使用来自表单的 hash 值。

```ruby
pos = Order.where("name = :name and pay_type = :pay_type", params[:order])
```

当然还可以更加简化。如果我们只是将 hash 作为参数，Rails 会将 hash 的键作为列名，而 hash 值作为查询匹配的值。所以将之前的代码简化之后如下：

```ruby
pos = Order.where(params[:order])
```

使用上一种条件查询方式需要小心，因为它将所有的键值对都作为匹配条件传入了。而另一种方法可以使查询参数更加明确。

```ruby
pos = Order.where(name: params[:name],
                  pay_type: params[:pay_type])
```

不论你使用的是哪种占位符，Active Record 都可以处理妥善，并将查询条件值替换至 SQL 中。使用这种方式的动态 SQL，Active Record 将使你免于 SQL 侵入攻击。

### 使用 Like 语法

我们常常会按下面代码一样在查询条件中使用 like 语法。

```ruby
# Doesn't work
User.where("name like '?%'", params[:name])
```

Rails 并不会将此 SQL 转换为条件，也不会懂得将姓名值替换至字符串中。最终，它可能会在 name 参数值的周围添加引号。正确的做法应该是构造完整的 like 语法，并将参数传入条件中。

```ruby
# Works
User.where("name like ?", params[:name]+"%")
```

当然，如果这样处理便需要考虑百分符号，它们将出现在 name 参数值的周围，被视作通配符处理。

### 构建返回记录

如今，我们已经知道了如何指定查询条件，接着让我们转换视线，来看看 ActiveRecord::Relation 支持的方法，首先从 `first()` 和 `all()` 开始。

如同你猜想的一样，`first()` 将返回 relation 中的第一条数据，如果 relation 为空将返回 nil。`to_a()` 也是类似的，它将把所有数据转换为数组返回，ActiveRecord::Relation 也支持许多 Array 对象的方法，比如 `each()` 和 `map()`，在调用这两个方法时一般会在后台先调用 `all()`。

要清晰地认识到这并不等同于查询。这些方法只是允许我们通过一些方式改变查询的结果，也就是在调用这些方法前调用其他方法。现在让我们看看这些方法。

**order**

SQL 并不会指定数据以某种特定排序返回，除非我们在查询时明确添加了 `order by` 语法。`order()` 方法允许我们在其中添加用于 `order by` 的条件。比如，下面的查询会返回所有 Dave 的订单，然后根据支付类型和购买日期排序（购买日期是使用降序排序）。

```ruby
orders = Order.where(name: 'Dave').
  order("pay_type, shipped_at DESC")
```

**limit**

通过 `limit()` 方法我们可以限制返回的数据数量。一般情况下，当使用限制方法时也会使用排序方法，以保证查询结果的一致性。比如，下列将返回前十个匹配的订单：

```ruby
orders = Order.where(name: 'Dave').
  order("pay_type, shipped_at DESC").
  limit(10)
```

**offset**

`offset()` 方法与 `limit()` 方法是紧密相关的，它可以指定返回数据从第一行开始的偏移量。

```ruby
# The view wants to display orders grouped into pages,
# where each page shows page_size orders at a time.
# This method returns the orders on page page_num (starting
# at zero)
def Order.find_on_page(page_num, page_size)
  order(:id).limit(page_size).offset(page_num * page_size)
end
```

通过 offset 和 limit 结合可以在结果中查询 n 行数据。

**select**

默认情况下 ActiveRecord::Relation 将获取数据库表中所有列的数据，相当于 `select * from ...`。通过 `select()` 方法可以用字符串替换 select 语法中的 `*`。

此方法让我们可以获取表中数据的子集。比如，podcasts 表包含了 title、speaker 和 date 信息，也含有占大量存储的 BLOB 类型的 MP3 数据。如果你只是想创建聊天列表，将每条数据的声音数据加载出来将降低效率，而 `select()` 能让我们选择自己需要加载的数据列。

```ruby
list = Talk.select("title, speaker, recorded_on")
```

**joins**

`joins()` 方法通过指定其他表而让基加入默认表中。插入 SQL 的参数处于 model 表名之后，第一个参数的指定条件之前，而且 join 语法是数据库特有的。下列代码将返回名为「Programming Ruby」的购买商品列表。

```ruby
LineItem.select('li.quantity').
  where("pr.title = 'Programming Ruby 1.9'").
  joins("as li inner join products as pr on li.product_id = pr.id")
```

**readonly**

`readonly()` 方法将使 ActiveRecord::Resource 返回的 Active Record 对象无法被存储回数据库中。

如果我们是通过 `joins()` 或 `select()` 方法获得的结果，这些结果将自动被标记为只读。

**group**

`group()` 方法会向 SQL 添加 `group by` 语法。

```ruby
summary = LineItem.select("sku, sum(amount) as amount").
                  group("sku")
```

**lock**

`lock()` 方法可以接收一个字符串参数。如果我们向其传递字符串，它将形成数据库语法中的一个 SQL 片段，用于指定某个类型的锁。比如，在 MySQL 中，共享锁只向我们提供一行中最后一个版本的数据，用于防止在我们获取数据时有人进行修改。我们将编写一段代码在账户余额充足的情况下进行取款，如下所示：

```ruby
Account.transaction do
  ac = Account.where(id: id).lock("LOCK IN SHARE MODE").first
  ac.balance -= amount if ac.balance > amount
  ac.save
end
```

如果我们没有向 `lock()` 方法传递字符串参数，而是传递 `true`，数据库默认会使用排他锁（通常情况下用于更新操作）。我们通常使用事务消除这种关于锁的需求。

数据库还可以做许多基础查询及可依赖的数据检索，同时也可以做一些数据简化分析。Rails 也提供了用于此功能的方法。

### 字段统计计算

### 领域

### 自己编写 SQL

### 重载数据

### 更新已存在的数据

#### save、save!、create 及 create!

### 删除数据

## 参与流程监控

### 将相关回调分组

## 事务

### 构建事务

## 总结

****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
