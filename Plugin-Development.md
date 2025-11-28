<h1>Plugin Development Tutorial</h1>

<h2>What is a Plugin?</h2>
<p>A plugin is a separate .NET assembly (.dll file) that contains code to extend the server's features. The server automatically loads these assemblies, allowing you to add new functionality without modifying core code.</p>

<h2>Prerequisites</h2>
<ul>
<li>.NET 8.0 SDK</li>
<li>C# IDE (Visual Studio 2022, VS Code, or JetBrains Rider)</li>
<li>UltimateServer source code</li>
</ul>

<h2>Step 1: Create a New Project</h2>
<pre><code class="language-bash">dotnet new classlib -n MyAwesomePlugin
cd MyAwesomePlugin</code></pre>

<h2>Step 2: Add Reference to Server</h2>
<p>Add the IPlugin interface to your project by copying <code>IPlugin.cs</code> and <code>PluginContext.cs</code> from the server project.</p>

<h2>Step 3: Implement IPlugin Interface</h2>
<p>Create <code>MainPlugin.cs</code>:</p>
<pre><code class="language-csharp">using System.Threading.Tasks;
using UltimateServer.Plugins;

namespace MyAwesomePlugin
{
    public class MainPlugin : IPlugin
    {
        public string Name => "My Awesome Plugin";
        public string Version => "1.0.0";

        public async Task OnLoadAsync(PluginContext context)
        {
            context.Logger.Log("Hello from My Awesome Plugin! I have been loaded.");
            await Task.CompletedTask;
        }

        public async Task OnUpdateAsync(PluginContext context)
        {
            context.Logger.Log("My Awesome Plugin has been updated.");
            await Task.CompletedTask;
        }

        public async Task OnUnloadAsync(PluginContext context)
        {
            context.Logger.Log("Goodbye! My Awesome Plugin is unloading.");
            await Task.CompletedTask;
        }
    }
}</code></pre>

<h2>Step 4: Build the Plugin</h2>
<pre><code class="language-bash">dotnet build -c Release</code></pre>

<h2>Step 5: Deploy the Plugin</h2>
<ol>
<li>Navigate to your UltimateServer root directory</li>
<li>Create a <code>plugins</code> folder if it doesn't exist</li>
<li>Copy <code>MyAwesomePlugin.dll</code> to the <code>plugins</code> folder</li>
</ol>

<h2>Step 6: Test the Plugin</h2>
<p>Start the server:</p>
<pre><code class="language-bash">dotnet Server.dll 11001 11002 11003</code></pre>

<p>You should see output like:</p>
<pre><code>🔌 Scanning for plugins in '.../UltimateServer/plugins'
🔌 Found valid assembly: MyAwesomePlugin, Version=1.0.0.0
✅ Loaded plugin: My Awesome Plugin v1.0.0
Hello from My Awesome Plugin! I have been loaded.
🔌 Plugin loading complete. 1 plugins loaded.</code></pre>

<h2>Advanced Plugin Features</h2>
<h3>Accessing Server Services</h3>
<pre><code class="language-csharp">public async Task OnLoadAsync(PluginContext context)
{
    // Access logger
    context.Logger.Log("Plugin loaded!");
    
    // Access configuration
    var authSystem = context.ServiceProvider.GetRequiredService<AuthenticationService>();;
    
    // Register custom commands or events
    await Task.CompletedTask;
}</code></pre>

<h3>Hot Reloading</h3>
<p>Update your plugin code, rebuild, and copy the new DLL to the plugins folder. The server will automatically reload it without restarting.</p>

<h2>Best Practices</h2>
<ul>
<li>Use meaningful plugin names and versions</li>
<li>Handle exceptions properly in lifecycle methods</li>
<li>Clean up resources in <code>OnUnloadAsync</code></li>
<li>Test plugins thoroughly before deployment</li>
</ul>