<h1 id="configuration-guide">Configuration Guide</h1>
    <p>This guide covers how to configure UltimateServer to meet your needs.</p>
    <h2 id="configuration-file-location">Configuration File Location</h2>
    <p>The main configuration file is located at <code>config.json</code> in the root directory of your UltimateServer installation.</p>
    <h2 id="basic-configuration">Basic Configuration</h2>
    <h3 id="server-settings">Server Settings</h3>
    <pre><code class="language-json">{
"Ip": "0.0.0.0",
"MaxConnections": 50,
"PluginsDirectory": "plugins"
}</code></pre>
    <ul>
        <li><code>Ip</code>: Server IP address to bind to (default: "0.0.0.0")</li>
        <li><code>MaxConnections</code>: Maximum number of concurrent connections (default: 50)</li>
        <li><code>PluginsDirectory</code>: The directory where the server scans for plugin DLLs (default: "plugins")</li>
    </ul>
    <h3 id="security-settings">Security Settings</h3>
    <pre><code class="language-json">{
"PasswordMinLength": 8,
"RequireSpecialChars": true,
"MaxFailedLoginAttempts": 5,
"LockoutDurationMinutes": 30,
"JwtExpiryHours": 24,
"RefreshTokenDays": 7
}</code></pre>
    <ul>
        <li><code>PasswordMinLength</code>: Minimum required length for user passwords</li>
        <li><code>RequireSpecialChars</code>: Enforces special characters in passwords</li>
        <li><code>MaxFailedLoginAttempts</code>: Number of failed attempts before account lockout</li>
        <li><code>LockoutDurationMinutes</code>: Duration of the account lockout</li>
        <li><code>JwtExpiryHours</code>: Expiration time for JWT access tokens</li>
        <li><code>RefreshTokenDays</code>: Expiration time for refresh tokens</li>
    </ul>
    <h3 id="performance-settings">Performance Settings</h3>
    <pre><code class="language-json">{
"MaxRequestSizeMB": 100,
"EnableCompression": true,
"CacheExpiryMinutes": 15,
"ConnectionPoolSize": 10
}</code></pre>
    <ul>
        <li><code>MaxRequestSizeMB</code>: Maximum size of HTTP requests in MB</li>
        <li><code>EnableCompression</code>: Enables Gzip/Deflate compression for HTTP responses</li>
        <li><code>CacheExpiryMinutes</code>: Default expiry time for cached items</li>
        <li><code>ConnectionPoolSize</code>: The number of connections to keep in the pool</li>
    </ul>
    <h2 id="example-configuration">Example Configuration</h2>
    <pre><code class="language-json">{
  "DebugMode": false,
  "PanelDomain": "panel.example.com",
  "Ip": "0.0.0.0",
  "MaxConnections": 50,
  "DashboardPasswordHash": "12345678",
  "PasswordMinLength": 8,
  "RequireSpecialChars": true,
  "MaxFailedLoginAttempts": 5,
  "LockoutDurationMinutes": 30,
  "JwtExpiryHours": 24,
  "RefreshTokenDays": 7,
  "MaxRequestSizeMB": 100,
  "EnableCompression": true,
  "CacheExpiryMinutes": 15,
  "ConnectionPoolSize": 10,
  "email_host": "your-smtp-service-provider-like-smtp.gmail.com",
  "email_port": 587,
  "email_username": "your-smtp-service-username",
  "email_password": "your-smtp-service-password",
  "email_useSsl": true
}</code></pre>
    <h2 id="environment-variables">Environment Variables</h2>
    <p>You can use environment variables to override configuration settings:</p>
    <ul>
        <li><code>ULTIMATESERVER_IP</code>: Override the IP address</li>
        <li><code>ULTIMATESERVER_MAX_CONNECTIONS</code>: Override the maximum connections</li>
        <li><code>ULTIMATESERVER_PLUGINS_DIR</code>: Override the plugins directory</li>
    </ul>
    <h2 id="command-line-arguments">Command Line Arguments</h2>
    <p>You can specify ports using command line arguments:</p>
    <pre><code class="language-bash">dotnet Server.dll &lt;Server_Port&gt; &lt;Dashboard_Port&gt; &lt;Voicechat_Port&gt; &lt;SFTP_Port&gt;</code></pre>
    <p>Example with custom ports:</p>
    <pre><code class="language-bash">dotnet Server.dll 12001 12002 12003 11004</code></pre>
    <h2 id="nginx-configuration">Nginx Configuration</h2>
    <p>For production deployments, it's recommended to use Nginx as a reverse proxy:</p>
    <pre><code class="language-nginx">server {
    listen 80;
    server_name your-domain.com;
    
    location / {
        proxy_pass http://localhost:11002;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}</code></pre>
    <h2 id="ssltls-configuration">SSL/TLS Configuration</h2>
    <p>To secure your dashboard with HTTPS:</p>
    <ol>
        <li>Obtain an SSL certificate (e.g., from Let's Encrypt)</li>
        <li>Configure Nginx:
            <pre><code class="language-nginx">server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    ssl_certificate /path/to/your/certificate.crt;
    ssl_certificate_key /path/to/your/private.key;
    
    location / {
        proxy_pass http://localhost:11002;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection keep-alive;
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$server_name$request_uri;
}</code></pre>
        </li>
    </ol>
    <h2 id="next-steps">Next Steps</h2>
    <p>After configuring your server:</p>
    <ul>
        <li><a href="Plugin-Development">Create custom plugins</a></li>
        <li><a href="Voice-Chat">Configure voice chat</a></li>
        <li><a href="API-Endpoints">Review the API documentation</a></li>
    </ul>