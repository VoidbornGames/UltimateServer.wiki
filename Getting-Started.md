<h1>Getting Started with UltimateServer</h1>

<h2>First Time Setup</h2>
<ol>
<li><strong>Install the server</strong> using the <a href="Installation">installation guide</a></li>
<li><strong>Start the server</strong> using your preferred method</li>
<li><strong>Access the dashboard</strong> at <code>http://your-server-ip:11002</code></li>
<li><strong>Login</strong> with default credentials:
<ul>
<li>Username: <code>admin</code></li>
<li>Password: <code>admin123</code></li>
</ul>
</li>
</ol>

<h2>Dashboard Overview</h2>
<h3>Stats Page</h3>
<ul>
<li>Real-time system monitoring (CPU, memory, disk, network)</li>
<li>Live performance charts</li>
<li>Connection statistics</li>
</ul>

<h3>Logs Page</h3>
<ul>
<li>Real-time server logs with color-coded levels</li>
<li>Log filtering and search</li>
<li>Automatic log rotation</li>
</ul>

<h3>Videos Page</h3>
<ul>
<li>Upload videos from URLs</li>
<li>Stream videos directly in the dashboard</li>
<li>Video library management</li>
</ul>

<h2>Basic Usage</h2>
<h3>Creating Users</h3>
<p>Use the registration API or implement user creation in your application:</p>
<pre><code class="language-bash">curl -X POST http://localhost:11002/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newuser",
    "email": "user@example.com",
    "password": "StrongPassword123!",
    "role": "player"
  }'</code></pre>

<h3>Server Commands</h3>
<p>The server supports several built-in TCP commands:</p>
<ul>
<li><code>createUser</code> - Create a new user account</li>
<li><code>loginUser</code> - Authenticate a user</li>
<li><code>listUsers</code> - Get a list of all users</li>
<li><code>say</code> - Echo a message back to the client</li>
<li><code>makeUUID</code> - Generate a unique identifier</li>
<li><code>stats</code> - Get server statistics</li>
</ul>

<h2>Next Steps</h2>
<ul>
<li><a href="Configuration">Configure your server</a></li>
<li><a href="Plugin-Development">Develop custom plugins</a></li>
<li><a href="API-Endpoints">Explore the API</a></li>
<li><a href="Voice-Chat">Set up voice chat</a></li>
</ul>