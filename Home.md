# HashMap代码详解-jdk1.8

## 原理


## HashMap构成方法

* 1.2.1 重要的变量与常量

  变量名称|用途|说明
  --|:--|:--
  initialCapacity|HashMap 初始容量|默认最大值MAXIMUM_CAPACITY
  loadFactor|负载因子|负载因子默认值DEFAULT_LOAD_FACTOR
  threshold|扩容阀值|当HashMap所容纳的值大于该值是需要进行扩容，该值一般等于initialCapacity*loadFactor
  MAXIMUM_CAPACITY|HashMap 容量最大值（1 << 30）2的30次方|当HashMap的容量大于这个值时，将不再扩容
  DEFAULT_LOAD_FACTOR|默认负载因子，值为0.75f
  TREEIFY_THRESHOLD|链表树化阀值，值为8|链表长度大于或等于树化阈值，则进行树化操作
  MIN_TREEIFY_CAPACITY|树化扩容阀值，值为64|当HashMap数组容量小于 MIN_TREEIFY_CAPACITY，优先进行扩容而不是树化


* 1.2.2 HashMap的构造方法不多，只有4个，构造方法做的事情不多，只是初始化一些重要的变量，而底层的数据结构是延迟到插入键值对数据时在进行初始化。HashMap的构造方法如下：
    ```
    //构造方法1：
    public HashMap() {
        this.loadFactor = DEFAULT_LOAD_FACTOR; // all other fields defaulted
    }

    //构造方法2：
    public HashMap(int initialCapacity) {
        this(initialCapacity, DEFAULT_LOAD_FACTOR);
    }

    //构造方法3：
    public HashMap(int initialCapacity, float loadFactor) {
        if (initialCapacity < 0)
            throw new IllegalArgumentException("Illegal initial capacity: " +
                                                initialCapacity);
        if (initialCapacity > MAXIMUM_CAPACITY)
            initialCapacity = MAXIMUM_CAPACITY;
        if (loadFactor <= 0 || Float.isNaN(loadFactor))
            throw new IllegalArgumentException("Illegal load factor: " +
                                                loadFactor);
        this.loadFactor = loadFactor;
        this.threshold = tableSizeFor(initialCapacity);
    }

    //构造方法4：
    public HashMap(Map<? extends K, ? extends V> m) {
        this.loadFactor = DEFAULT_LOAD_FACTOR;
        putMapEntries(m, false);
    } 
    ```

    上面4个构造方法中，大家常用的是构造方法1，方法1很简单，只是将loadFactor(负载因子)初始化为默认值（0.75f）；方法2，则是传入了HashMap的初始化长度，负载因子还是默认的0.75f,紧接着就调用了构造方法3，方法3做了2个值的初始化，第一加载因子，第二扩容阀值，如果输入的hashmap长度大于默认的最大值（MAXIMUM_CAPACITY），将HashMap长度调整为默认的最大值。方法4则是将另外一个map拷贝映射到自己存储结构中来，这个方法比较少用。

    方法3，输入了HashMap的初始长度和负载因子，但是扩容阀值threshold确不是上面介绍的initialCapacity*loadFactor而是调用了tableSizeFor方法。
    ```
    static final int tableSizeFor(int cap) {
        int n = cap - 1;
        n |= n >>> 1;
        n |= n >>> 2;
        n |= n >>> 4;
        n |= n >>> 8;
        n |= n >>> 16;
        return (n < 0) ? 1 : (n >= MAXIMUM_CAPACITY) ? MAXIMUM_CAPACITY : n + 1;
    }
    ```
    这里对n做了5次与或运算，结果就是取比cap大的最小的2次幂。比如:
    |十进制|二进制|运算|运算后结果（二进制）
    --|:--|:--|:--
    cap= 34|00010010|
    n=33||cap-1|00010001
    n||n >>> 1|00001000
    n||n \|= n >>> 1|00011001
    n||n \|= n >>> 2|00011111
    n||n \|= n >>> 4|00011111
    n||n \|= n >>> 8|00011111
    n|63|n \|= n >>> 16|00011111 
    所以tableSizeFor最终返回的是n+1=64,  
    00001000  
    00010001  
    这两个数求与或：00011001



   
