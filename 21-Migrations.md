Rails 鼓励敏捷的开发方式。我们并不期望第一次就做到完美。相反，我们编写测试，以及与客户积极沟通修正我们对需求的理解。

要按上述方式工作必须有一组实践方法支撑我们。通过编写测试帮助我们设计接口，当我们进行修改时有安全的网络支持，并且通过版本控制管理源文件，这样我们便能在遇到问题时撤回以及管理日复一日的改动。

但应用中还有其他模块需要修改，这个模块我们无法直接通过版本控制管理。Rails 应用中的数据库 schema 始终贯穿我们的整个开发过程，有时添加一个表，有时重命名一个字段等等。毕竟数据库也是跟随应用的代码逐步变化的。

在 Rails 中，通过 migration 可以支撑我们的数据库变化需求。在开发 Depot 的过程中我们一直在使用它，在 62 页开始创建 products 表时已经开始使用，在 119 页向 line_items 表添加数量字段时也使用过。现在是时候深入学习 migration 如何运作以及我们能够用它做什么。

## 创建及运行 Migration

migration 是一种 Ruby 源文件，位于应用的 db/migrate 路径下。每个 migration 文件的名字都是以一串数据（通常是 14 位）加下划线开头。这些数字是 migration 的关键，它们是每个 migration 的版本号。

版本号是 migration 被创建时的 UTC 时间戳。从左至右，前 4 位数字表示年份，接下来的每两位数字分别表示月份、日、时、分和秒，所有的时间都是基于伦敦的格林威治皇家观测站太阳时。因为 migration 的创建不算频繁，所以版本号精确到秒，两个人获取到相同时间戳的机会极小。而且使用时间戳可以避免字符大小写排序的风险。

Depot 中的 db/migrate 文件夹内容如下：

![list of migrations](https://i.loli.net/2021/02/08/GkEco4WCHFUqXAf.png)

虽然可以手工创建 migration 文件，不过使用生成器会更加方便（极少出现错误）。在创建 Depot 时我们已经看到，有两个生成器的功能是创建 migration 文件。

  - model 生成器会创建 migration，以此创建与 model 相关的表（如果你没有使用 `--skip-migration` 参数）。就像下方展示的一样，创建 model discount 时也会创建名为 yyyyMMddhhmmss_create_discount.rb 的 migration 文件：

![generate model discount](https://i.loli.net/2021/02/08/xgISh6TODQZfJKn.png)

  - 你也可以单独生成 migration。

![individually generate migration](https://i.loli.net/2021/02/08/CogcnW8bFkHxl5t.png)

稍后我们将剖析 migration，我们将学习 migration 文件的内容。但现在我们要按步骤从头开始学习，先了解如何运行 migration。

### 运行 Migration

migration 通过 Rake 命令 `db:migrate` 运行。

`rake db:migrate`

要了解接下来发生了什么需要深入 Rails 内部。

在每个 Rails 数据库内部 migration 都维护了 `schema_migrations` 表。其中一个字段为 `version`，每次成功执行 migration 都会记录一行。

当运行 `rake db:migrate` 时 Rake 任务会先确定 `schema_migration` 是否存在。如果不存在它将被创建。

然后 migration 代码会查找 db/migrate 中的 migration 文件，然后跳过已经在表中记录过版本号（也就是文件名前的数字）的文件。接着会应用 migration 记录器，在 `schema_migrations` 表中创建记录。

如果我们再次运行 migration 什么事都不会发生。migration 文件的版本号会与数据库中的记录匹配，所以并没有 migration 可以运行。

但如果我们随后创建一个新 migration 文件，它的版本号并不存在数据库中。即使版本号比已经运行的 migration 早，它也属于没有运行过的 migration。当多个用户使用同一个版本控制仓库时这种情况时有发生。如果此时再运行 migration，只有新创建的 migration 文件会被执行。也就是说 migration 并不是按顺序执行的，所以我们要确保 migration 是独立的。否则你需要将数据库重置为前一状态然后按顺序执行 migration。

通过 `rake db:migrate` 的 `VERSION=` 参数可以指定执行的版本。

`rake db:migrate VERSION=2012113000000009`

如果指定的版本号大于已经执行过的所有 migration，这些 migration 都将被执行。

但是，如果指定版本号小于 `schema_migration` 任意数据时会发生与众不同的事。这种情况下，Rails 都会寻找相应版本的 migration 并撤销。这个过程将一直重复，直到 `schema_migrations` 表中没有版本号高于命令行中指定的版本号。也就是说，migration 会逆向执行，使 schema 回到你指定的版本。

你也可以重复操作一个或多个 migration。

`rake db:migrate:redo STEP=3`

`redo` 默认回滚一个 migration，不过通过 `STEP=` 参数可以回滚多个 migration。

## 剖析 Migration

migration 是 `ActiveRecord::Migration` 的子类。而且 migration 必须包含 `up()` 和 `down()` 方法。

```ruby
class SomeMeaningfulName < ActiveRecord::Migration
	def up
		# ...
	end

	def down
		# ...
	end
end
```

类名将大写字符转为小写字符，并且单词之间使用下划线连接便是除去版本号后的 migration 文件名。比如，上面的例子对应 migration 文件名为 `2012113000000017_some_meaningful_name.rb`。migration 不能使用相同的类名。

`up()` 方法是运行 schema 变化时使用，`down()` 方法摊销这些变化。更具体一点的例子如下，有个向 `orders` 表添加 `e_mail` 字段的 migration：

```ruby
class AddEmailToOrders < ActiveRecord::Migration
	def up
		add_column :orders, :e_mail, :string
	end

	def down
		remove_column :orders, :e_mail
	end
end
```

`down()` 方法是如何摊销 `up()` 造成的影响呢？

不过上述代码有些重复的地方。在许多情况下，Rails 会自动撤销指定的操作。比如，与 `add_column()` 相反的就是 `remove_column()`。在这些例子中，将 `up()` 重命名为 `change()`，你就能消除对 `down()` 的需要。

```ruby
class AddEmailToOrders < ActionRecord::Migration
	def change
		add_column :orders, :email, :string
	end
end
```

现在还不是特别清楚？

### 字段类型

`add_column` 的第三个参数用于指定数据库字段的类型。在前一个例子中，我们指定 `e_mail` 字段的类型为 `string`。但这是什么意思呢？通常数据库不使用 `string` 类型。

必须要记住 Rails 希望尽力使应用与数据库相互独立，你即可以使用 SQLite3 开发，也可以使用 Postgres 部署，只要你愿意。但不同数据库的字段类型名并不相同。如果你的 migration 字段类型是基于 SQLite3 的，它很可能就无法应用于 Postgres 数据库。所以 Rails migration 通过使用逻辑类型隔离数据库。如果你正基于 SQLite3 数据开发，`string` 类型将创建 `varchar(255)` 类型的字段。对于 Postgres，同样的 migration 将添加 `char varying(255)` 类型的字段。

migration 支持的类型为 `:binary`、`:boolean`、`:date`、`:datetime`、`:decimal`、`:float`、`:integer`、`:string`、`:text`、`:time` 和 `:timestamp`。

|            | db2          | mysql        | openbase   | oracle        |
|------------|--------------|--------------|------------|---------------|
| :binary    | blob(32768)  | blob         | object     | blob          |
| :boolean   | decimal(1)   | tinyint(1)   | boolean    | number(1)     |
| :date      | date         | date         | date       | date          |
| :datetime  | timestamp    | datetime     | datetime   | date          |
| :decimal   | decimal      | decimal      | decimal    | decimal       |
| :float     | float        | float        | float      | number        |
| :integer   | int          | int(11)      | integer    | number(38)    |
| :string    | varchar(255) | varchar(255) | char(4096) | varchar2(255) |
| :text      | clob(32768)  | text         | text       | clob          |
| :time      | time         | time         | time       | date          |
| :timestamp | timestamp    | datetime     | timestamp  | date          |

|            | postgresql | sqlite       | sqlserver    | sybase       |
|------------|------------|--------------|--------------|--------------|
| :binary    | bytea      | blob         | image        | image        |
| :boolean   | boolean    | boolean      | bit          | bit          |
| :date      | date       | date         | date         | datetime     |
| :datetime  | timestamp  | datetime     | datetime     | datetime     |
| :decimal   | decimal    | decimal      | decimal      | decimal      |
| :float     | float      | float        | float(8)     | float(8)     |
| :integer   | integer    | integer      | int          | int          |
| :string    | (note 1)   | varchar(255) | varchar(255) | varchar(255) |
| :text      | text       | text         | text         | text         |
| :time      | time       | datetime     | time         | time         |
| :timestamp | timestamp  | datetime     | datetime     | timestamp    |

在 migration 中定义中字段时可以使用三个参数，小数还有另外两个参数。每个参数都以 `key: value` 键值对的方式提供。常用的参数有下列几种：

**null: true or false**

如果设置为 `false`，数据库字段会添加 `not null` 限制（如果数据库支持非空的话）。注意，这与 `presence: true` 验证是相互独立的，`presence: true` 在 model 层执行。

**limit: size**

此属性设置字段的容量。最常见的是数据库的字符串大小的定义。

**default: value**

此属性可以设置字段的默认值。虽然它由数据库执行，但在初始化或存储新建的 model 对象时并不能看见它的痕迹。你必须从数据库加载对象时才能看到数据。要注意，默认值在运行 migration 时会处理一次，所以下面的代码在运行时会给字段设置默认的日期和时间：

`add_column :orders, :placed_at, :datetime, default: Time.now`

小数字段还可以设置额外参数 `:precision` 和 `:scale`。`:precision` 可以设置数字的总位数，`:scale` 决定了小数点处于哪个位置（也就是说它决定了小数位数）。如果小数的设置为 precision 5 scale 0，它将能够存储 -99,999 至 +99,999 之间的数字。设置 precision 5 scale 2 的小数可以存储 -999.99 至 +999.99 间的数字。

`:precision` 和 `:scale` 对于小数类型字段也是选填的。但是，数据库间差异性让我们强烈推荐使用小数类型字段时配置这两个参数。

下面是一些 使用 migration 类型和参数的字段定义：

```ruby
add_column :orders, :attn, :string, limit: 100
add_column :orders, :order_type, :integer
add_column :orders, :ship_class, :string, null: false, default: 'priority'
add_column :orders, :amount, :decimal, precision: 8, scale: 2
```

### 重命名列

当我重构代码时，通常会修改变量名使其更有意义。migration 也允许我们重命名数据库字段名。比如，在我们添加了 `e_mail` 一周后觉得它并不是恰当的名字，所以我们打算创建一个 migration 通过 `rename_column()` 方法重命名它。

```ruby
class RenameEmailColumn < ActiveRecord::Migration
	def change
		rename_column :orders, :email, :customer_email
	end
end
```

因为 `rename_column()` 可以反向操作，所以 `up()` 与 `down()` 并不需要按顺序使用它。

要注意重命名并不会清除已经存在的数据，而且要小心重命名操作并不是被所有适配器支持。

### 修改列

`change_column()` 方法能够修改列的类型或者此列配置的参数。使用方式与 `add_column` 一样，不过需要指定已经存在的列名。比如说订单的类型字段当前是整型，但我们需要将它修改为字符串。因为我们想保持已经存在的数据，所以订单类型的值会从 `123` 转变为 `"123"`。稍后我们还会在 `"new"` 和 `"existing"` 使用非整型数。

将整型字段修改为字符串类型十分容易。

```ruby
def up
	change_column :orders, :order_type, :string
end
```

但是数据的返回转换会出现问题。我们尝试将 `down()` 方法写出来。

```ruby
def down
	change_column :orders, :order_type, :integer
end
```

但是，如果此字段已经存储了数据比如 [new]。`down()` 将无法处理，[new] 无法被转换为整型。如果这里的转换能够正常进行，那么 migration 也能正常运行。如果我们希望创建一个单向 migration，就需要阻止它的 `down()` 方法执行。在这个例子中，Rails 提供了一个特殊的异常供我们抛出。

```ruby
class ChangeOrderTypeToString < ActiveRecord::Migration
	def up
		change_column :orders, :order_type, :string, null: false
	end

	def down
		raise ActiveRecord::IrreversibleMigration
	end
end
```

`ActiveRecord:IrreversibleMigration` 是 Rails 提供的异常名，当你试图调用 `change()` 方法而它又无法自动回滚时将抛出此异常。

## 管理表

### 创建表的参数

### 重命名表

### rename_table 的问题

### 定义索引

### 主键

### 无主键表

## Migration 优化

### 使用原生 SQL

### 定制信息和基准

## 当 Migration 腐坏时

## Migration 外的 Schema 操作

## 总结
****

> 本文翻译自《Agile Web Development with Rails 4》，目的为学习所用，如有转载请注明出处。
