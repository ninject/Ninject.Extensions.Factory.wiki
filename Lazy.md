Sometimes it is necessary to defer the resolution of a dependency for reasons such being overly expensive to create during startup and/or being rarely used. In these cases, one can have a Lazy&lt;IDepndency&gt; injected instead of IDependency.

When employing this mechanism, the creation of the dependency is deferred until the .Value of the Lazy is accessed for the first time. This lazy-created instance will then be reused for all subsequent accesses to .Value.

The following illustrates how to utilise Func&lt;T&gt;-injection:

<pre class="syntax brush-csharp">
class Foo
{
    readonly Lazy&lt;Bar&gt; lazyBar;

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

It is not necessary to perform any Bindings etc. to enable the Lazy&lt;T&gt; mechanism; it is processed implicitly  by the default [instance provider](factory-interface%3a-custom-instance-providers)