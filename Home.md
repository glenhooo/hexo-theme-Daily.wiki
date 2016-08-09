Welcome to the hexo-theme-Daily wiki!

## Q: 如何自定义底部widget？
A: 在`_config.yml`文件中配置：
```yml
# widget
#   title: 标题（如：关于本站/友情链接/关于作者...）
#   content: 内容（html标签）
widget:
  title: 关于本站
  content: <p>替换为你的网站简介</p>
```

## Q: 如何在文章中添加评论？
A: 编辑站点的 `_config.yml` ，添加 `disqus_shortname` 字段，设置如下
```yml
disqus_shortname: your-disqus-shortname
```
如需取消某个页面的评论，在md文件的front-matter中增加
```
comments: false
```
---
> ps: wiki仍在更新中...
