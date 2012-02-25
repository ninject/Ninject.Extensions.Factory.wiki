# Factory interface - named bindings

Sometimes there is the need to create differnet instances of an interface using named bindings. The default instace provider of the extension has the convention that it tries to return an instance using a named binding whenever a method starts with “Get”. E.g. 

<pre class="syntax brush-csharp">IFoo GetMySpecialFoo()</pre> 

is equal to:

<pre class="syntax brush-csharp">resolutionRoot.Get<IFoo>("MySpecialFoo");</pre>

If you prefere string based named binding selection you can use a [custom instance provider](Factory-interface,-custom-instance-provider) like this:

<pre class="syntax brush-csharp">
private class UseFirstArgumentAsNameInstanceProvider : StandardInstanceProvider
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

this.Bind&lt;IMyFactory&gt;().ToFactory(() => new UseFirstArgumentAsNameInstanceProvider());
</pre>