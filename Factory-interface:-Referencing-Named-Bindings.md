# Factory interface: Referencing Named Bindings

In some cases when employing an [Abstract Factory](http://en.wikipedia.org/wiki/Abstract_Factory_pattern) using the extension, one wants to use a specific Named Binding (i.e., where the Bind&lt;T&gt; expression terminates in a .Named("name") subexpression). The default instance provider of the extension used a convention of attempting to resolve an instance based on a named binding whenever the name of the method declaration on the abstract factory interface method starts with “Get”. For instance:-

<pre class="syntax brush-csharp">IFoo GetMySpecialFoo()</pre> 

leads to the internally generated code performing the equivalent of the following resolution call:

<pre class="syntax brush-csharp">resolutionRoot.Get&lt;IFoo&gt;("MySpecialFoo");</pre>

## Example customisation: Treating the first factory method parameter as a name specifier

If you wish to control the binding name based on a string in your code rather than this convention, this can be achieved by hooking in a [custom instance provider](Factory interface   custom instance provider) implemented as follows:-

<pre class="syntax brush-csharp">
class UseFirstArgumentAsNameInstanceProvider : StandardInstanceProvider
{
    protected override string GetName(System.Reflection.MethodInfo methodInfo, object[] arguments)
    {
        return (string)arguments[0];
    }

    protected override Parameters.ConstructorArgument[] GetConstructorArguments(System.Reflection.MethodInfo methodInfo, object[] arguments)
    {
        return base.GetConstructorArguments(methodInfo, arguments).Skip(1).ToArray();
    }
}
</pre>

using the following Binding expression syntax:-

<pre class="syntax brush-csharp">
this.Bind&lt;IMyFactory&gt;().ToFactory(() => new UseFirstArgumentAsNameInstanceProvider());
</pre>