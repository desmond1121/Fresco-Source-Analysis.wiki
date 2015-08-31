##Builder

通常名为XXXBuilder类，用于复杂的对象构建，可以将初始化过程中的一些判断封装起来，并为未提供的属性设置默认值等，通常只需要一句`.build()`即可方便地构建对象。

##Supplier

继承`Supplier`接口的类，它将一类对象包装起来。当获取对象需要教复杂的语句时，可以使用简单的`.get()`就可以获取到对象。接口原型：

    public interface Supplier<T> {
      T get();
    }
