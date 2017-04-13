```
1、当采用ajax处理请求的时候，在views函数中使用
return render(request,'XXX.html',{'error':form.get_error()})
返回渲染模板时,会优先处理ajax请求，遇到错误将不会执行 
return render(request,'XXX.html',{'error':forms.get_error()}),
可以采用return JsonResponse({'error':form.get_error()})
将错误返回给ajax来处理。

```