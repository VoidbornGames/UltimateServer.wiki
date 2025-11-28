<h1 id="installation-guide">Installation Guide</h1>
    <p>This guide will walk you through installing UltimateServer on your system.</p>
    <h2 id="system-requirements">System Requirements</h2>
    <ul>
        <li>Operating System: Ubuntu 22.04 or Ubuntu 24.04</li>
        <li>.NET 8.0 SDK or Runtime</li>
        <li>PHP 8.3</li>
        <li>Nginx</li>
        <li>Docker (optional, but recommended)</li>
    </ul>
    <h2 id="prerequisites">Prerequisites</h2>
    <p>Before installing UltimateServer, ensure you have the following:</p>
    <ul>
        <li>Sufficient disk space for server files and any media content</li>
        <li>Open ports for connections (default: 11001 for server, 11002 for web dashboard)</li>
        <li>Open UDP port for voice chat (default: 11003)</li>
        <li>Open port for SFTP (default: 11004)</li>
        <li>Appropriate permissions to install software</li>
    </ul>
    <h2 id="installation-steps">Installation Steps</h2>
    <h3 id="method-1-automated-installation-script">Method 1: Automated Installation Script</h3>
    <p>The easiest way to install UltimateServer is using the automated installation script:</p>
    <pre><code class="language-bash">bash &lt;(curl -s https://raw.githubusercontent.com/VoidbornGames/Ultimate_C_Sharp_Server/main/install.sh)</code></pre>
    <p>This script will:</p>
    <ol>
        <li>Install all required dependencies</li>
        <li>Configure the server environment</li>
        <li>Set up the necessary directory structure</li>
        <li>Configure firewall rules for the required ports</li>
    </ol>
    <h3 id="method-2-manual-installation">Method 2: Manual Installation</h3>
    <p>If you prefer to install manually:</p>
    <ol>
        <li>Clone the repository:
            <pre><code class="language-bash">git clone https://github.com/VoidbornGames/Ultimate_C_Sharp_Server.git
cd Ultimate_C_Sharp_Server</code></pre>
        </li>
        <li>Install .NET 8.0:
            <pre><code class="language-bash"># For Ubuntu 22.04/24.04
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install -y dotnet-sdk-8.0</code></pre>
        </li>
        <li>Install PHP 8.3:
            <pre><code class="language-bash">sudo apt update
sudo apt install php8.3-fpm php8.3-cli php8.3-mysql php8.3-curl php8.3-json</code></pre>
        </li>
        <li>Install Nginx:
            <pre><code class="language-bash">sudo apt update
sudo apt install nginx</code></pre>
        </li>
        <li>Configure Nginx for the dashboard:
            <pre><code class="language-bash">sudo nano /etc/nginx/sites-available/ultimateserver</code></pre>
            Add the following configuration:
            <pre><code class="language-nginx">server {
    listen 11002;
    server_name localhost;
    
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
            Enable the site:
            <pre><code class="language-bash">sudo ln -s /etc/nginx/sites-available/ultimateserver /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx</code></pre>
        </li>
        <li>Open the required ports in your firewall:
            <pre><code class="language-bash">sudo ufw allow 11001/tcp
sudo ufw allow 11002
sudo ufw allow 11003/udp
sudo ufw allow 11004</code></pre>
        </li>
    </ol>
    <h2 id="docker-installation-recommended">Docker Installation (Recommended)</h2>
    <p>For users who prefer containerized deployments:</p>
    <ol>
        <li>Build the Docker image:
            <pre><code class="language-bash">docker build -t ultimateserver .</code></pre>
        </li>
        <li>Run the container:
            <pre><code class="language-bash">docker run -p 11001:11001 -p 11002:11002 -p 11003:11003/udp ultimateserver</code></pre>
        </li>
        <li>For persistent data storage:
            <pre><code class="language-bash">docker run -d \
  -p 11001:11001 \
  -p 11002:11002 \
  -p 11003:11003/udp \
  -v /path/to/your/data:/app/data \
  -v /path/to/your/logs:/app/logs \
  -v /path/to/your/plugins:/app/plugins \
  --name ultimateserver \
  ultimateserver</code></pre>
        </li>
    </ol>
    <h2 id="verification">Verification</h2>
    <p>Once the server is running, you can verify it's working correctly by:</p>
    <ol>
        <li>Checking the console output for any errors</li>
        <li>Opening the dashboard in your web browser at <code>http://your-server-ip:11002</code></li>
        <li>Logging in with the default credentials (admin/admin123)</li>
        <li>Confirming you can access the dashboard features</li>
    </ol>
    <h2 id="next-steps">Next Steps</h2>
    <p>After installation, consider:</p>
    <ul>
        <li><a href="Configuration.html">Configuring your server</a></li>
        <li><a href="Plugin-Development-Tutorial.html">Creating custom plugins</a></li>
        <li><a href="Video-Management.html">Setting up video management</a></li>
        <li><a href="Voice-Chat.html">Configuring voice chat</a></li>
    </ul>