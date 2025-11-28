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
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "dGhpcy1pcy1hLXJlZnJlc2gtdG9rZW4...",
  "expiresIn": 86400,
  "user": {
    "id": "uuid",
    "username": "admin",
    "email": "admin@example.com",
    "role": "admin"
  }
}</code></pre>
    <h3 id="post-apirefresh-token">POST /api/refresh-token</h3>
    <p>Get a new access token using a refresh token.</p>
    <p><strong>Request Body:</strong></p>
    <pre><code class="language-json">{
  "refreshToken": "dGhpcy1pcy1hLXJlZnJlc2gtdG9rZW4..."
}</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expiresIn": 86400
}</code></pre>
    <h3 id="post-apilogout">POST /api/logout</h3>
    <p>Invalidate the user's refresh token.</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <h2 id="user-management">User Management</h2>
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
  "id": "uuid",
  "username": "newuser",
  "email": "user@example.com",
  "role": "player",
  "createdAt": "2023-01-01T00:00:00Z"
}</code></pre>
    <h3 id="get-apiusers">GET /api/users</h3>
    <p>Get a list of all users (requires admin role).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "users": [
    {
      "id": "uuid",
      "username": "admin",
      "email": "admin@example.com",
      "role": "admin",
      "createdAt": "2023-01-01T00:00:00Z"
    },
    {
      "id": "uuid2",
      "username": "user",
      "email": "user@example.com",
      "role": "player",
      "createdAt": "2023-01-02T00:00:00Z"
    }
  ],
  "total": 2
}</code></pre>
    <h2 id="system-information">System Information</h2>
    <h3 id="get-stats">GET /stats</h3>
    <p>Get basic server statistics (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "uptime": "2 days, 3 hours, 45 minutes",
  "connectedClients": 5,
  "totalConnections": 42,
  "memoryUsage": "128.5 MB",
  "cpuUsage": "12.3%"
}</code></pre>
    <h3 id="get-system">GET /system</h3>
    <p>Get detailed system performance data (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "cpu": {
    "usage": 12.3,
    "cores": 4,
    "model": "Intel Core i7-9700K"
  },
  "memory": {
    "total": 16384,
    "used": 8192,
    "available": 8192,
    "usagePercentage": 50
  },
  "disk": {
    "total": 500000,
    "used": 250000,
    "available": 250000,
    "usagePercentage": 50
  },
  "network": {
    "bytesReceived": 1048576,
    "bytesSent": 524288,
    "interfaces": [
      {
        "name": "eth0",
        "bytesReceived": 1048576,
        "bytesSent": 524288
      }
    ]
  }
}</code></pre>
    <h3 id="get-logs">GET /logs</h3>
    <p>Get recent server logs (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Query Parameters:</strong></p>
    <ul>
        <li><code>level</code>: Filter by log level (Info, Warning, Error, Security)</li>
        <li><code>limit</code>: Maximum number of log entries to return (default: 100)</li>
        <li><code>offset</code>: Number of entries to skip (default: 0)</li>
    </ul>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "logs": [
    {
      "timestamp": "2023-01-01T12:00:00Z",
      "level": "Info",
      "message": "Server started successfully",
      "source": "Server"
    },
    {
      "timestamp": "2023-01-01T12:01:00Z",
      "level": "Warning",
      "message": "High memory usage detected",
      "source": "MemoryMonitor"
    }
  ],
  "total": 2
}</code></pre>
    <h2 id="plugin-management">Plugin Management</h2>
    <h3 id="post-apireload">POST /api/plugins/reload</h3>
    <p>Triggers a scan and reload of all plugins in the plugins directory (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "message": "Plugin reload initiated",
  "plugins": [
    {
      "name": "My Awesome Plugin",
      "version": "1.0.0",
      "status": "loaded"
    }
  ]
}</code></pre>
    <h3 id="get-apivideos">GET /api/plugins</h3>
    <p>Get a list of all loaded plugins (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "plugins": [
    {
      "name": "My Awesome Plugin",
      "version": "1.0.0",
      "status": "loaded",
      "loadedAt": "2023-01-01T12:00:00Z"
    }
  ],
  "total": 1
}</code></pre>
    <h2 id="video-management">Video Management</h2>
    <h3 id="get-videos">GET /videos</h3>
    <p>List all available videos (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Query Parameters:</strong></p>
    <ul>
        <li><code>limit</code>: Maximum number of videos to return (default: 20)</li>
        <li><code>offset</code>: Number of videos to skip (default: 0)</li>
    </ul>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "videos": [
    {
      "id": "uuid",
      "filename": "example.mp4",
      "title": "Example Video",
      "duration": 120,
      "size": 10485760,
      "thumbnail": "/videos/thumbnails/example.jpg",
      "uploadedAt": "2023-01-01T12:00:00Z"
    }
  ],
  "total": 1
}</code></pre>
    <h3 id="post-upload-url">POST /upload-url</h3>
    <p>Upload a video from a URL (requires authentication).</p>
    <p><strong>Headers:</strong></p>
    <pre><code>Authorization: Bearer &lt;your-jwt-token&gt;</code></pre>
    <p><strong>Request Body:</strong></p>
    <pre><code class="language-json">{
  "url": "https://example.com/video.mp4",
  "title": "My Video"
}</code></pre>
    <p><strong>Response:</strong></p>
    <pre><code class="language-json">{
  "id": "uuid",
  "filename": "my-video.mp4",
  "title": "My Video",
  "status": "uploading",
  "progress": 0
}</code></pre>
    <h3 id="get-videosfilename">GET /videos/{filename}</h3>
    <p>Stream a video file (requires authentication).</p>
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
  "error": "Invalid input",
  "details": "The password does not meet the complexity requirements"
}</code></pre>
    <h3 id="401-unauthorized">401 Unauthorized</h3>
    <pre><code class="language-json">{
  "error": "Authentication required",
  "details": "Please provide a valid JWT token"
}</code></pre>
    <h3 id="403-forbidden">403 Forbidden</h3>
    <pre><code class="language-json">{
  "error": "Access denied",
  "details": "You don't have permission to access this resource"
}</code></pre>
    <h3 id="404-not-found">404 Not Found</h3>
    <pre><code class="language-json">{
  "error": "Resource not found",
  "details": "The requested video does not exist"
}</code></pre>
    <h3 id="500-internal-server-error">500 Internal Server Error</h3>
    <pre><code class="language-json">{
  "error": "Server error",
  "details": "An unexpected error occurred while processing your request"
}</code></pre>
    <h2 id="sdks-and-client-libraries">SDKs and Client Libraries</h2>
    <h3 id="c-client">C# Client</h3>
    <pre><code class="language-csharp">using UltimateServer.Client;

// Create a client instance
var client = new UltimateServerClient("https://your-server.com:11002");

// Authenticate
await client.LoginAsync("admin", "admin123");

// Get system stats
var stats = await client.GetSystemStatsAsync();
Console.WriteLine($"CPU Usage: {stats.Cpu.Usage}%");

// Upload a video
var video = await client.UploadVideoFromUrlAsync("https://example.com/video.mp4", "My Video");
Console.WriteLine($"Video uploaded with ID: {video.Id}");</code></pre>
    <h3 id="javascript-client">JavaScript Client</h3>
    <pre><code class="language-javascript">import { UltimateServerClient } from 'ultimateserver-client';

// Create a client instance
const client = new UltimateServerClient('https://your-server.com:11002');

// Authenticate
await client.login('admin', 'admin123');

// Get system stats
const stats = await client.getSystemStats();
console.log(`CPU Usage: ${stats.cpu.usage}%`);

// Upload a video
const video = await client.uploadVideoFromUrl('https://example.com/video.mp4', 'My Video');
console.log(`Video uploaded with ID: ${video.id}`);</code></pre>
    <h2 id="websocket-api">WebSocket API</h2>
    <p>UltimateServer also provides a WebSocket API for real-time updates:</p>
    <h3 id="connecting-to-the-websocket">Connecting to the WebSocket</h3>
    <pre><code class="language-javascript">const ws = new WebSocket('wss://your-server.com:11002/ws');

// Authenticate
ws.onopen = () => {
  ws.send(JSON.stringify({
    type: 'auth',
    token: 'your-jwt-token'
  }));
};

// Handle messages
ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Received:', data);
};</code></pre>
    <h3 id="real-time-events">Real-time Events</h3>
    <p>The WebSocket API provides real-time updates for:</p>
    <ul>
        <li>System performance metrics</li>
        <li>Log entries</li>
        <li>Client connections/disconnections</li>
        <li>Plugin status changes</li>
    </ul>
    <p>Example event message:</p>
    <pre><code class="language-json">{
  "type": "system-stats",
  "data": {
    "cpu": {
      "usage": 15.2
    },
    "memory": {
      "usagePercentage": 52.3
    }
  },
  "timestamp": "2023-01-01T12:00:00Z"
}</code></pre>