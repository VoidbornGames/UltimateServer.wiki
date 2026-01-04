<h1 id="installation-guide">Installation Guide</h1>
    <p>This guide will walk you through installing UltimateServer on your system.</p>
    <h2 id="system-requirements">System Requirements</h2>
    <ul>
        <li>Operating System: Ubuntu 22.04 or Ubuntu 24.04</li>
        <li>PHP 8.3</li>
        <li>Nginx</li>
    </ul>
    <h2 id="prerequisites">Prerequisites</h2>
    <p>Before installing UltimateServer, ensure you have the following:</p>
    <ul>
        <li>Sufficient disk space for server files and any media content</li>
        <li>Open ports for connections (default: 11001 for server, 11002 for web dashboard)</li>
        <li>Open UDP port for voice chat (default: 11003)</li>
        <li>Open port for SFTP (default: 11004)</li>
    </ul>
    <h2 id="installation-steps">Installation Steps</h2>
    <h3 id="method-1-automated-installation-script">Automated Installation Script</h3>
    <p>The easiest way to install UltimateServer is using the automated installation script:</p>
    <pre><code class="language-bash">bash &lt;(curl -s https://raw.githubusercontent.com/VoidbornGames/UltimateServer/refs/heads/main/%E2%80%8Einstall.sh%E2%80%8E)</code></pre>
    <p>This script will:</p>
    <ol>
        <li>Install all required dependencies</li>
        <li>Configure the server environment</li>
        <li>Set up the necessary directory structure</li>
        <li>Configure firewall rules for the required ports</li>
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
        <li><a href="Configuration">Configuring your server</a></li>
        <li><a href="Plugin-Development-Tutorial">Creating custom plugins</a></li>
        <li><a href="Video-Management">Setting up video management</a></li>
        <li><a href="Voice-Chat">Configuring voice chat</a></li>
    </ul>