Django 模型类的Meta是一个内部类，它用于定义一些Django模型类的行为特性。以下对此作一总结：
Model 元数据就是 "不是一个字段的任何数据" -- 比如排序选项, admin 选项等等.
*abstract ：抽象类
    这个属性是定义当前的模型类是不是一个抽象类。所谓抽象类是不会对应数据库表的。一般我们用它来归纳一些公共属性字段，然后继承它的子类可以继承这些字段。比如下面的代码中Human是一个抽象类，Employee是一个继承了Human的子类，那么在运行syncdb命令时，不会生成Human表，但是会生成一个Employee表，它包含了Human中继承来的字段，以后如果再添加一个Customer模型类，它可以同样继承Human的公共属性：

```
class Human(models.Model):
    name=models.CharField(max_length=100)
    GENDER_CHOICE=((u'M',u'Male'),(u'F',u'Female'),)
    gender=models.CharField(max_length=2,choices=GENDER_CHOICE,null=True)
    class Meta:
        abstract=True
class Employee(Human):
    joint_date=models.DateField()
class Customer(Human):
    first_name=models.CharField(max_length=100)
    birth_day=models.DateField()

```
上面的代码，执行Python manage.py syncdb 后的输出结果入下，可以看出Human表并没有被创建:

```
    $ python manage.py syncdb
      Creating tables ...
      Creating table myapp_employee
      Creating table myapp_customer
      Installing custom SQL ...
      Installing indexes ...
      No fixtures found.

```

*app_label: 模型不在对应的app下的时候，需要指定属于哪个app
app_label这个选项只在一种情况下使用，就是你的模型类不在默认的应用程序包下的models.py文件中，这时候你需要指定你这个模型类是那个应用程序的。比如你在其他地方写了一个模型类，而这个模型类是属于myapp的，那么你这是需要指定为：
app_label='myapp'

*db_table :自定义数据库表名
db_table是用于指定自定义数据库表名的。Django有一套默认的按照一定规则生成数据模型对应的数据库表名，如果你想使用自定义的表名，就通过这个属性指定，比如：
db_table ='my_owner_table'

*db_tablespace :数据库表空间
有些数据库有数据库表空间，比如Oracle。你可以通过db_tablespace来指定这个模型对应的数据库表放在哪个数据库表空间。

*managed:
由于Django会自动根据模型类生成映射的数据库表，如果你不希望Django这么做，可以把managed的值设置为False。

*order_with_respect_to:
这个选项一般用于多对多的关系中，它指向一个关联对象。就是说关联对象找到这个对象后它是经过排序的。指定这个属性后你会得到一个get_XXX_order()和set_XXX_order（）的方法,通过它们你可以设置或者回去排序的对象。

*ordering: 模型对象返回的记录结果集是按照哪个字段排序的
这个字段是告诉Django模型对象返回的记录结果集是按照哪个字段排序的。比如下面的代码：
ordering=['order_date'] # 按订单升序排列
ordering=['-order_date'] # 按订单降序排列，-表示降序
ordering=['?order_date'] # 随机排序，？表示随机

*permissions :
permissions主要是为了在Django Admin管理模块下使用的，如果你设置了这个属性可以让指定的方法权限描述更清晰可读。

*proxy : 代理模型使用的

*unique_together:让两个字段保持唯一性
unique_together这个选项用于：当你需要通过两个字段保持唯一性时使用。
比如假设你希望，一个Person的FirstName和LastName两者的组合必须是唯一的，那么需要这样设置：
unique_together = (("first_name", "last_name"),)

*verbose_name : 
verbose_name的意思很简单，就是给你的模型类起一个更可读的名字：verbose_name = "pizza" 。

*verbose_name_plural:
这个选项是指定，模型的复数形式是什么，比如：
verbose_name_plural = "stories"
如果不指定Django会自动在模型名称后加一个’s’









