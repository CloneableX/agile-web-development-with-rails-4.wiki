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

#### 一对一关系

#### 一对多关系

#### 多对多关系

## 创建、读取、更新及删除（CRUD）

### 创建新数据

### 读取已存在的数据

### SQL 和 Active Record

### 使用 Like 语法

### 构建返回记录

#### order

#### limit

#### offset

#### select

#### joins

#### readonly

#### group

#### lock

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
