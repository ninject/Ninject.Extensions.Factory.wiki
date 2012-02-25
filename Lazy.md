Sometimes the creation of a dependency must be postponed because it uses a lot of resources or it is heavy to create and rarely used. In this case you can inject Lazy instead of IDependency. This way, the creation of the dependency will be postponed until the Value of the Lazy is accessed the first time. This instance will be reused for all following accesses to Value.

<pre class="syntax brush-csharp">
public class Foo
{
    private Lazy&lt;Bar&gt; lazyBar;
    public Foo(Lazy&lt;Bar&gt; bar)
    {
        this.lazyBar = bar;
    }
 
    public void Do()
    {
        var bar = this.lazyBar.Value;
        ...
    }
}
</pre>