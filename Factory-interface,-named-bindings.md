# Factory interface - named bindings

Sometimes there is the need to create differnet instances of an interface using named bindings. The default instace provider of the extension has the convention that it tries to return an instance using a named binding whenever a method starts with “Get”. E.g. 

<pre class="syntax brush-csharp">IFoo GetMySpecialFoo()</pre> 

is equal to:

<pre class="syntax brush-csharp">resolutionRoot.Get<IFoo>("MySpecialFoo");</pre>