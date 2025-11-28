<h1>Running UltimateServer</h1>

<h2>Default Configuration</h2>
<pre><code class="language-bash">dotnet Server.dll 11001 11002 11003</code></pre>

<h2>Custom Ports</h2>
<pre><code class="language-bash">dotnet Server.dll &lt;Server_Port&gt; &lt;Dashboard_Port&gt; &lt;Voicechat_Port&gt;</code></pre>

<h2>Docker (Recommended)</h2>
<pre><code class="language-bash">docker build -t ultimateserver .
docker run -p 11001:11001 -p 11002:11002 -p 11003:11003/udp ultimateserver</code></pre>

<h2>Service Management</h2>
<h3>Systemd Service (Linux)</h3>
<p>Create /etc/systemd/system/ultimateserver.service:</p>
<pre><code class="language-ini">[Unit]
Description=UltimateServer
After=network.target

[Service]
Type=simple
User=ultimateserver
WorkingDirectory=/opt/ultimateserver
ExecStart=/usr/bin/dotnet /opt/ultimateserver/Server.dll 11001 11002 11003
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target</code></pre>

<p>Enable and start the service:</p>
<pre><code class="language-bash">sudo systemctl enable ultimateserver
sudo systemctl start ultimateserver</code></pre>

<h2>Port Configuration</h2>
<ul>
<li>11001: Main server TCP port</li>
<li>11002: Web dashboard HTTP port</li>
<li>11003: Voice chat UDP port</li>
</ul>

<h2>Environment Variables</h2>
<pre><code class="language-bash">export ULTSERVER_IP="0.0.0.0"
export ULTSERVER_MAXCONNECTIONS=50
export ULTSERVER_PLUGINS_DIR="plugins"</code></pre>