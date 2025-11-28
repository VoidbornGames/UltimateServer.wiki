<h1 id="-real-time-voice-chat">🎤 Real-Time Voice Chat</h1>
    <p>UltimateServer includes a high-performance, low-latency voice chat server that allows multiple clients to communicate in real-time.</p>
    <h2 id="how-it-works">How It Works</h2>
    <p>The voice server runs on a separate UDP port. Clients capture audio from their microphone, compress it, and send it to the server. The server then forwards this audio data to all other connected clients, who play it back through their speakers.</p>
    <h2 id="features">Features</h2>
    <ul>
        <li><strong>Low-Latency UDP</strong>: Built on UDP for real-time communication with minimal delay</li>
        <li><strong>High-Quality Audio</strong>: Supports clear 16-bit audio at 16kHz for natural-sounding voice</li>
        <li><strong>Multi-Client Support</strong>: Seamlessly connect multiple clients for group conversations</li>
        <li><strong>Robust Client Management</strong>: Automatically handles client connections and disconnections</li>
        <li><strong>Easy-to-Use Client</strong>: A simple C# client library is provided for quick integration</li>
    </ul>
    <h2 id="configuration">Configuration</h2>
    <p>The voice chat server is configured using the following command-line argument:</p>
    <pre><code class="language-bash">dotnet Server.dll &lt;Server_Port&gt; &lt;Dashboard_Port&gt; &lt;Voicechat_Port&gt; &lt;SFTP_Port&gt;</code></pre>
    <p>By default, the voice chat server runs on port 11003.</p>
    <h2 id="using-the-voice-client">Using the Voice Client</h2>
    <p>A sample C# client application is provided to connect to the voice server. You can run multiple instances of this client to simulate a conversation.</p>
    <h3 id="running-the-client">Running the Client</h3>
    <pre><code class="language-bash"># Run the first client
dotnet VoiceClient.dll

# Run the second client (from a different terminal)
dotnet VoiceClient.dll</code></pre>
    <h3 id="building-the-client">Building the Client</h3>
    <p>If you want to modify or extend the voice client:</p>
    <ol>
        <li>Navigate to the VoiceClient directory</li>
        <li>Build the project:
            <pre><code class="language-bash">dotnet build</code></pre>
        </li>
        <li>Run the client:
            <pre><code class="language-bash">dotnet run</code></pre>
        </li>
    </ol>
    <h2 id="integrating-voice-chat-into-your-application">Integrating Voice Chat into Your Application</h2>
    <h3 id="c-integration">C# Integration</h3>
    <p>To integrate voice chat into your C# application:</p>
    <ol>
        <li>Add a reference to the VoiceClient library</li>
        <li>Create a new instance of the VoiceClient:
            <pre><code class="language-csharp">using UltimateServer.VoiceChat;
   
var client = new VoiceClient("your-server-ip", 11003);
await client.ConnectAsync();</code></pre>
        </li>
        <li>Start sending audio:
            <pre><code class="language-csharp">await client.StartSendingAsync();</code></pre>
        </li>
        <li>Start receiving audio:
            <pre><code class="language-csharp">client.AudioReceived += (sender, e) => {
   // Play the received audio
   PlayAudio(e.AudioData);
};
   
await client.StartReceivingAsync();</code></pre>
        </li>
        <li>Disconnect when done:
            <pre><code class="language-csharp">await client.DisconnectAsync();</code></pre>
        </li>
    </ol>
    <h3 id="web-integration">Web Integration</h3>
    <p>To integrate voice chat into a web application:</p>
    <ol>
        <li>Use WebRTC to capture audio from the microphone:
            <pre><code class="language-javascript">navigator.mediaDevices.getUserMedia({ audio: true })
  .then(stream => {
    // Process the audio stream
  })
  .catch(err => {
    console.error('Error accessing microphone:', err);
  });</code></pre>
        </li>
        <li>Send audio data to the server using WebSocket:
            <pre><code class="language-javascript">const ws = new WebSocket('ws://your-server-ip:11003');
   
ws.onopen = () => {
  console.log('Connected to voice server');
};
   
ws.onmessage = (event) => {
  // Play the received audio
  const audioData = event.data;
  playAudio(audioData);
};
   
// Send audio data
function sendAudioData(audioData) {
  ws.send(audioData);
}</code></pre>
        </li>
    </ol>
    <h2 id="troubleshooting">Troubleshooting</h2>
    <h3 id="client-cannot-connect">Client Cannot Connect</h3>
    <ol>
        <li>Ensure the <code>VoicePort</code> (default 11003) is open in your server's firewall and, if applicable, in your hosting provider's network security group.</li>
        <li>Remember that UDP traffic must be allowed.</li>
    </ol>
    <h3 id="no-audio-on-second-client">No Audio on Second Client</h3>
    <p>This is often caused by <strong>Symmetric NAT</strong> when both clients are on the same local network. For testing, try connecting clients from different networks. The server will log when a client connects and forwards packets.</p>
    <h3 id="poor-audio-quality-or-noise">Poor Audio Quality or Noise</h3>
    <ol>
        <li>Ensure the client application has permission to access the microphone in your OS settings.</li>
        <li>The provided client uses a high-quality format by default; using lower quality formats (like 8-bit) can introduce noise.</li>
    </ol>
    <h3 id="server-receives-no-data">Server Receives No Data</h3>
    <p>If the server logs show no new client connections, use a network packet sniffer like <code>tcpdump</code> on the server host or <a href="https://www.wireshark.org/">Wireshark</a> on the client to verify if UDP packets are being sent and received.</p>