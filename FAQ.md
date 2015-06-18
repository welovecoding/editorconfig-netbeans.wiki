## FAQ

#### Why can't I see the `.editorconfig` file in NetBeans' project tree?

NetBeans hides the .editorconfig files by default but you can change it's regex pattern to:

```
^(CVS|SCCS|vssver.?\.scc|#.*#|%.*%|_svn)$|~$|^\.(?!htaccess|editorconfig|jshintrc|DS_Store|gitattributes|gitignore$|.*\.yml$).*$
```

**Screenshot**

![](http://picload.org/image/iorlrci/screenshot-1.png)

See: https://github.com/welovecoding/editorconfig-netbeans/issues/72