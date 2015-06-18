### FAQ

#### I am getting the `java.lang.UnsupportedClassVersionError`, what can I do?

This is most likely because you don't use Java 8 but Java 8 is required to make our plugin work. You can check your Java version with the command `java -version` you can find out on your command prompt / terminal which version you are using. You need `java version "1.8.0"` or later.

#### Why can't I see the `.editorconfig` file in NetBeans' project tree?

NetBeans hides the .editorconfig files by default but you can change it's regex pattern to:

```
^(CVS|SCCS|vssver.?\.scc|#.*#|%.*%|_svn)$|~$|^\.(?!htaccess|editorconfig|jshintrc|DS_Store|gitattributes|gitignore$|.*\.yml$).*$
```

**Screenshot**

![](http://picload.org/image/iorlrci/screenshot-1.png)

See: https://github.com/welovecoding/editorconfig-netbeans/issues/72