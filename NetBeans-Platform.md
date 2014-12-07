Where does NetBeans install itself?

```
C:\Program Files\glassfish-4.1
C:\Program Files\NetBeans 8.0.1
C:\Users\Benny\.nbi
C:\Users\Benny\.netbeans-derby
C:\Users\Benny\AppData\Roaming\NetBeans
```

Read file attributes

```java
import org.openide.filesystems.FileObject;

...

FileObject fo ...
Object value = fo.getAttribute("myKey");

if (value != null) {
  ...
}
```