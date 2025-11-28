<h1 id="troubleshooting">Troubleshooting</h1>
    <p>This guide helps you resolve common issues with UltimateServer. If you encounter a problem not listed here, please check the server logs and consider <a href="https://github.com/VoidbornGames/Ultimate_C_Sharp_Server/issues">creating an issue</a>.</p>
    <h2 id="server-startup-issues">Server Startup Issues</h2>
    <p>If the server fails to start, it's often due to a dependency injection configuration error.</p>
    <ol>
        <li><strong>Check Logs</strong>: The console output will show the exact error message, such as "Unable to resolve service for type 'System.String'".</li>
        <li><strong>Verify Packages</strong>: Ensure the <code>Microsoft.Extensions.DependencyInjection</code> NuGet package is installed.</li>
        <li><strong>Check Program.cs</strong>: Make sure all services (like `FilePaths`, `ServerSettings`) are registered in the DI container.</li>
    </ol>
    <h2 id="voice-chat-issues">Voice Chat Issues</h2>
    <ol>
        <li><strong>Client Cannot Connect:</strong> Ensure the <code>VoicePort</code> (default 11003) is open in your server's firewall and, if applicable, in your hosting provider's network security group. Remember that UDP traffic must be allowed.</li>
        <li><strong>No Audio on Second Client:</strong> This is often caused by <strong>Symmetric NAT</strong> when both clients are on the same local network. For testing, try connecting clients from different networks. The server will log when a client connects and forwards packets.</li>
        <li><strong>Poor Audio Quality or Noise:</strong> Ensure the client application has permission to access the microphone in your OS settings. The provided client uses a high-quality format by default; using lower quality formats (like 8-bit) can introduce noise.</li>
        <li><strong>Server Receives No Data:</strong> If the server logs show no new client connections, use a network packet sniffer like <code>tcpdump</code> on the server host or <a href="https://www.wireshark.org/">Wireshark</a> on the client to verify if UDP packets are being sent and received.</li>
    </ol>
    <h2 id="videos-not-loading">Videos Not Loading</h2>
    <ol>
        <li>Check that the video file exists on the server in the <code>data/videos/uploads</code> directory.</li>
        <li>Verify the video format is supported (MP4, WebM, OGG, AVI, MOV, MKV).</li>
        <li>Check your browser's developer console for error messages (e.g., 404 Not Found, 401 Unauthorized).</li>
        <li>Ensure your authentication token is valid and has not expired.</li>
        <li>Check file permissions on the video files and directories.</li>
    </ol>
    <h2 id="login-issues">Login Issues</h2>
    <ol>
        <li>Verify the default credentials: <code>admin</code> / <code>admin123</code>.</li>
        <li>Check that your browser allows cookies from the server domain.</li>
        <li>Clear your browser cache and cookies for the server site, then try again.</li>
        <li>Check server logs for any authentication-related errors.</li>
        <li>If you have forgotten your password, you may need to reset it manually in the user database or contact an administrator.</li>
    </ol>
    <h2 id="performance-issues">Performance Issues</h2>
    <ol>
        <li>Monitor CPU and memory usage in the <a href="http://your-server-ip:11002">dashboard</a>.</li>
        <li>Check the number of active connections, as a high number could impact performance.</li>
        <li>Review the logs for any error messages that might indicate a problem.</li>
        <li>Consider increasing <code>MaxConnections</code> or <code>ConnectionPoolSize</code> in your <code>config.json</code> if you are expecting high traffic.</li>
        <li>Ensure the server has sufficient resources (CPU, RAM, Disk I/O).</li>
    </ol>
    <h2 id="plugin-issues">Plugin Issues</h2>
    <ol>
        <li><strong>Plugin not loading:</strong> Check the server console for errors when the plugin directory is scanned. Common issues include missing dependencies or not implementing the <code>IPlugin</code> interface correctly.</li>
        <li><strong>Plugin error on load:</strong> An exception in your plugin's <code>OnLoadAsync</code> method will prevent it from loading. Wrap your code in a try-catch block and log any exceptions.</li>
        <li><strong>Hot-reload not working:</strong> Ensure you are replacing the correct <code>.dll</code> file in the <code>plugins</code> folder. The server automatically detects changes and reloads plugins.</li>
    </ol>
    <h2 id="getting-more-help">Getting More Help</h2>
    <p>If you're still experiencing issues:</p>
    <ul>
        <li><a href="https://github.com/VoidbornGames/Ultimate_C_Sharp_Server/issues">Search existing issues</a> to see if someone has already reported the problem.</li>
        <li><a href="https://github.com/VoidbornGames/Ultimate_C_Sharp_Server/issues/new">Create a new issue</a> with detailed information about your problem, including steps to reproduce, error messages, and your environment.</li>
    </ul>