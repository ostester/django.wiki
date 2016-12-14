需求：
在views中返回的url需要返回到具体的某一篇文章的评论列表
```
return redirect(reverse('cms_comment_manage',args=(number,)))

django源码：
def reverse(viewname, urlconf=None, args=None, kwargs=None, current_app=None):
```
根据源码得出：
第一个参数就是使用的view方法
第二个args参数可以传入需要的参数，比如文章的id。即可实现跳转到指定文章。
