# Factory interface - custom instance provider

In some cases the default instance provider doesn’t meet your requirements. In this case you can do your own implementation with a custom behavior. This is done by implementing the IInstanceProvider interface:

<pre class="syntax brush-csharp">
/// &lt;summary&gt;
/// Provides instances to the interceptor.
/// &lt;/summary&gt;
public interface IInstanceProvider
{
    /// &lt;summary>
    /// Gets an instance for the specified method and arguments.
    /// &lt;/summary>
    /// &lt;param name="instanceResolver"&lt;The instance resolver.&lt;/param&gt;
    /// &lt;param name="methodInfo"&gt;The method info of the method that was called on the factory.&lt;/param&gt;
    /// &lt;param name="arguments"&gt;The arguments that were passed to the factory.&lt;/param&gt;
    /// &lt;returns&gt;The newly created instance.&lt;/returns&gt;
    object GetInstance(IInstanceResolver instanceResolver, MethodInfo methodInfo, object[] arguments);
}
</pre>

In most cases it is easier to derive from the [StandardInstanceProvider](https://github.com/ninject/ninject.extensions.factory/blob/master/src/Ninject.Extensions.Factory/Factory/StandardInstanceProvider.cs) and overload the required methods to change the behavior. It implements the GetInstances class for you and handles the the special cases of IEnumerable, ICollection, IList and arrays for you and provides the following methods that can be overriden to specify which type, parameters, name and condition is used to resolve the instance:

<table>
    <tr>
        <th>Method</th>
        <th>Comment</th>
    </tr>
    <tr>
        <td><pre class="syntax brush-csharp">Type GetType(
    MethodInfo methodInfo, 
    object[] arguments)</pre>
        </td>
        <td>This method can be used to override the default behavior that the resolved type is the return type of the executed method.</td>
    </tr>
    <tr>
        <td><pre class="syntax brush-csharp">string GetName(
    MethodInfo methodInfo, 
    object[] arguments)</pre>
        </td>
        <td>Here you can override the name. The default behavior is described in the previous chapter.</td>
    </tr>
    <tr>
        <td><pre class="syntax brush-csharp">ConstructorArgument[] GetConstructorArguments(
    MethodInfo methodInfo, 
    object[] arguments)</pre>
        </td>
        <td>Override this method in case you need another than the default convention for parameters. The default implementation will create a constructor argument for each parameter using the same parameter name as the one of the factory method.</td>
    </tr>
    <tr>
        <td><pre class="syntax brush-csharp">Func GetConstraint(
    MethodInfo methodInfo, 
    object[] arguments)</pre>
        </td>
        <td>In case you want to to use a constraint you need to override this method. The default implementation doesn’t use constraints.</td>
    </tr>
</table>