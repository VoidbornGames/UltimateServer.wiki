<h1 id="api-reference">API Reference</h1>
<p>This document provides a comprehensive reference for the UltimateServer API.</p>
<h2 id="authentication">Authentication</h2>
<p>Most API endpoints require authentication using JWT tokens. To obtain a token, use the login endpoint:</p>
<h3 id="post-apilogin">POST /api/login</h3>
<p>Authenticate a user and get a JWT token.</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "username": "admin",
  "password": "admin123",
  "rememberMe": true
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcy1pcy1hLXJlZnJlc2gtdG9rZW4...",
  "user": {
    "username": "admin",
    "role": "admin",
    "email": "admin@example.com"
  }
}</code></pre>
<h3 id="post-apiregister">POST /api/register</h3>
<p>Register a new user.</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "username": "newuser",
  "email": "user@example.com",
  "password": "StrongPassword123!",
  "role": "player"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcy1pcy1hLXJlZnJlc2gtdG9rZW4...",
  "user": {
    "username": "newuser",
    "role": "player",
    "email": "user@example.com"
  }
}</code></pre>
<h3 id="post-apirequest-password-reset">POST /api/request-password-reset</h3>
<p>Request a password reset link to be sent to an email.</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "email": "user@example.com"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "If an account with that email exists, a password reset link has been sent."
}</code></pre>
<h3 id="post-apiconfirm-password-reset">POST /api/confirm-password-reset</h3>
<p>Confirm a password reset using a token.</p>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "email": "user@example.com",
  "token": "the-reset-token-from-email",
  "newPassword": "NewStrongPassword123!"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Password has been reset successfully."
}</code></pre>
<h2 id="system-information">System Information</h2>
<h3 id="get-stats">GET /stats</h3>
<p>Get basic server statistics (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "uptime": "04:15:30",
  "users": 2,
  "maxConnections": 100,
  "protocol": 1
}</code></pre>
<h3 id="get-system">GET /system</h3>
<p>Get detailed system performance data (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "cpuUsage": 12.3,
  "memoryMB": 1024.5,
  "diskUsedGB": 250.0,
  "diskTotalGB": 500.0,
  "netSentMB": 1024.5,
  "netReceivedMB": 2048.8
}</code></pre>
<h3 id="get-logs">GET /logs</h3>
<p>Get recent server logs (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">[
  "2023-10-27 10:00:00 [Info] Server started successfully",
  "2023-10-27 10:01:00 [Warning] High memory usage detected",
  "2023-10-27 10:02:00 [Error] Failed to connect to database"
]</code></pre>
<h2 id="plugin-management">Plugin Management</h2>
<h3 id="get-apivideos">GET /api/plugins</h3>
<p>Get a list of all loaded plugins (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "plugins": [
    {
      "id": "MyAwesomePlugin",
      "name": "My Awesome Plugin",
      "version": "1.0.0",
      "enabled": true
    }
  ]
}</code></pre>
<h3 id="post-apipluginsupload">POST /api/plugins/upload</h3>
<p>Upload a new plugin file (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;
Content-Type: multipart/form-data</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code>file: &lt;plugin.dll&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Plugin uploaded and reloaded successfully."
}</code></pre>
<h3 id="post-apireload">POST /api/plugins/reload</h3>
<p>Triggers a scan and reload of all plugins in the plugins directory (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Plugins reloaded successfully."
}</code></pre>
<h2 id="marketplace">Marketplace</h2>
<h3 id="get-apimarketplace">GET /api/marketplace</h3>
<p>Get a list of plugins available from the marketplace (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "plugins": [
    {
      "name": "CoolPlugin",
      "description": "A very cool plugin.",
      "downloadLink": "https://example.com/CoolPlugin.dll"
    }
  ]
}</code></pre>
<h3 id="post-apimarketplacedownload">POST /api/marketplace/download</h3>
<p>Queue a plugin for download from the marketplace (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "CoolPlugin",
  "downloadLink": "https://example.com/CoolPlugin.dll"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Download request for 'CoolPlugin.dll' has been queued and will be processed."
}</code></pre>
<h2 id="site-management">Site Management</h2>
<h3 id="get-apisites">GET /api/sites</h3>
<p>Get a list of all managed sites (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "MySite": {
    "Name": "MySite",
    "Port": 8080,
    "RootPath": "/path/to/my/site"
  }
}</code></pre>
<h3 id="post-apisites">POST /api/sites</h3>
<p>Create a new site (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "NewSite",
  "port": 8081
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Site created successfully"
}</code></pre>
<h3 id="delete-apisites">DELETE /api/sites</h3>
<p>Delete an existing site (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "name": "OldSite"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Site deleted successfully"
}</code></pre>
<h2 id="process-management">Process Management</h2>
<h3 id="get-apiprocesslist">GET /api/process/list</h3>
<p>Get a list of running process names (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "processesName": [
    "chrome",
    "explorer",
    "UltimateServer"
  ]
}</code></pre>
<h3 id="post-apiprocesskill">POST /api/process/kill</h3>
<p>Kill a running process by name (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "processName": "notepad"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Proccess stop request for 'notepad' has been queued and will be processed."
}</code></pre>
<h2 id="video-management">Video Management</h2>
<h3 id="get-videos">GET /videos</h3>
<p>List all available video filenames (requires user authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">[
  "example.mp4",
  "another_video.avi"
]</code></pre>
<h3 id="post-upload-url">POST /upload-url</h3>
<p>Upload a video from a URL (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
<p><strong>Request Body:</strong></p>
<pre><code class="language-json">{
  "url": "https://example.com/video.mp4"
}</code></pre>
<p><strong>Response:</strong></p>
<pre><code class="language-json">{
  "success": true,
  "message": "Video downloaded successfully."
}</code></pre>
<h3 id="get-videosfilename">GET /videos/{filename}</h3>
<p>Stream a video file (requires admin authentication).</p>
<p><strong>Headers:</strong></p>
<pre><code>Authorization: Bearer &lt;your-jwt-token&gt;
Range: bytes=0-1023</code></pre>
<p><strong>Response:</strong></p>
<p>Video file content with appropriate headers:</p>
<pre><code>Content-Type: video/mp4
Content-Length: 10485760
Accept-Ranges: bytes
Content-Range: bytes 0-1023/10485760</code></pre>
<h2 id="error-responses">Error Responses</h2>
<p>All API endpoints may return error responses with appropriate HTTP status codes:</p>
<h3 id="400-bad-request">400 Bad Request</h3>
<pre><code class="language-json">{
  "success": false,
  "message": "Invalid input"
}</code></pre>
<h3 id="401-unauthorized">401 Unauthorized</h3>
<p>When authentication is required but not provided or is invalid.</p>
<h3 id="403-forbidden">403 Forbidden</h3>
<p>When authentication is valid, but the user does not have the required role (e.g., 'admin').</p>
<h3 id="404-not-found">404 Not Found</h3>
<pre><code class="language-json">{
  "success": false,
  "message": "Resource not found"
}</code></pre>
<h3 id="500-internal-server-error">500 Internal Server Error</h3>
<pre><code class="language-json">{
  "success": false,
  "message": "Server error"
}</code></pre>