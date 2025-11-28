<h1 id="video-management-guide">Video Management Guide</h1>
    <p>UltimateServer provides a comprehensive video management system that allows you to upload, store, and stream videos directly through the web dashboard or API.</p>
    <h2 id="supported-video-formats">Supported Video Formats</h2>
    <p>UltimateServer supports the following video formats:</p>
    <ul>
        <li>MP4 (video/mp4)</li>
        <li>WebM (video/webm)</li>
        <li>OGG (video/ogg)</li>
        <li>AVI (video/x-msvideo)</li>
        <li>MOV (video/quicktime)</li>
        <li>MKV (video/x-matroska)</li>
    </ul>
    <h2 id="uploading-videos">Uploading Videos</h2>
    <h3 id="using-the-web-dashboard">Using the Web Dashboard</h3>
    <ol>
        <li>Log in to the dashboard at <code>http://your-server-ip:11002</code></li>
        <li>Navigate to the <strong>Videos</strong> tab</li>
        <li>Enter a video URL in the upload field</li>
        <li>Optionally provide a title for the video</li>
        <li>Click <strong>Download</strong> to upload the video to the server</li>
        <li>Monitor the upload progress in the dashboard</li>
        <li>Once uploaded, the video will appear in your video library with a thumbnail preview</li>
    </ol>
    <h3 id="using-the-api">Using the API</h3>
    <p>You can also upload videos using the API:</p>
    <pre><code class="language-bash">curl -X POST "http://your-server-ip:11002/upload-url" \
  -H "Authorization: Bearer &lt;your-jwt-token&gt;" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/video.mp4",
    "title": "My Video"
  }'</code></pre>
    <h2 id="video-storage">Video Storage</h2>
    <p>Videos are stored in the following directory structure:</p>
    <pre><code>data/
└── videos/
    ├── uploads/
    │   ├── video1.mp4
    │   ├── video2.webm
    │   └── ...
    └── thumbnails/
        ├── video1.jpg
        ├── video2.jpg
        └── ...</code></pre>
    <h2 id="video-streaming">Video Streaming</h2>
    <h3 id="http-range-requests">HTTP Range Requests</h3>
    <p>UltimateServer supports HTTP Range requests for efficient video streaming. This allows clients to request specific portions of a video file, enabling:</p>
    <ul>
        <li>Progressive loading</li>
        <li>Seeking to different parts of the video</li>
        <li>Bandwidth-efficient streaming</li>
    </ul>
    <h3 id="authentication-protection">Authentication Protection</h3>
    <p>All video content is protected by authentication. Clients must provide a valid JWT token to access video files.</p>
    <h3 id="streaming-with-video-players">Streaming with Video Players</h3>
    <p>You can integrate UltimateServer videos with standard HTML5 video players:</p>
    <pre><code class="language-html">&lt;video controls&gt;
  &lt;source src="http://your-server-ip:11002/videos/my-video.mp4" type="video/mp4"&gt;
  Your browser does not support the video tag.
&lt;/video&gt;</code></pre>
    <p>For authenticated requests, you'll need to include the JWT token:</p>
    <pre><code class="language-javascript">const video = document.querySelector('video');
const videoUrl = 'http://your-server-ip:11002/videos/my-video.mp4';

fetch(videoUrl, {
  headers: {
    'Authorization': `Bearer ${yourJwtToken}`
  }
})
.then(response => response.blob())
.then(blob => {
  const url = URL.createObjectURL(blob);
  video.src = url;
});</code></pre>
    <h2 id="video-management-api">Video Management API</h2>
    <h3 id="list-videos">List Videos</h3>
    <p>Get a list of all available videos:</p>
    <pre><code class="language-bash">curl -X GET "http://your-server-ip:11002/videos" \
  -H "Authorization: Bearer &lt;your-jwt-token&gt;"</code></pre>
    <p>Response:</p>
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
    <h3 id="get-video-details">Get Video Details</h3>
    <p>Get detailed information about a specific video:</p>
    <pre><code class="language-bash">curl -X GET "http://your-server-ip:11002/videos/uuid/details" \
  -H "Authorization: Bearer &lt;your-jwt-token&gt;"</code></pre>
    <p>Response:</p>
    <pre><code class="language-json">{
  "id": "uuid",
  "filename": "example.mp4",
  "title": "Example Video",
  "duration": 120,
  "size": 10485760,
  "format": "mp4",
  "resolution": "1920x1080",
  "bitrate": 5000,
  "thumbnail": "/videos/thumbnails/example.jpg",
  "uploadedAt": "2023-01-01T12:00:00Z",
  "views": 42
}</code></pre>
    <h3 id="delete-video">Delete Video</h3>
    <p>Delete a video from the server:</p>
    <pre><code class="language-bash">curl -X DELETE "http://your-server-ip:11002/videos/uuid" \
  -H "Authorization: Bearer &lt;your-jwt-token&gt;"</code></pre>
    <h2 id="video-thumbnails">Video Thumbnails</h2>
    <p>UltimateServer automatically generates thumbnails for uploaded videos. Thumbnails are stored in the <code>data/videos/thumbnails/</code> directory and are accessible via the <code>/videos/thumbnails/{filename}</code> endpoint.</p>
    <h2 id="configuration-options">Configuration Options</h2>
    <p>You can configure video management settings in the <code>config.json</code> file:</p>
    <pre><code class="language-json">{
  "VideoSettings": {
    "MaxFileSizeMB": 500,
    "AllowedFormats": ["mp4", "webm", "ogg", "avi", "mov", "mkv"],
    "ThumbnailWidth": 320,
    "ThumbnailHeight": 240,
    "ThumbnailQuality": 80,
    "EnableStreaming": true,
    "StreamingChunkSize": 1048576
  }
}</code></pre>
    <h2 id="performance-considerations">Performance Considerations</h2>
    <h3 id="storage">Storage</h3>
    <ul>
        <li>Ensure you have sufficient disk space for video storage</li>
        <li>Consider using a separate disk or network storage for large video collections</li>
        <li>Monitor disk usage regularly</li>
    </ul>
    <h3 id="bandwidth">Bandwidth</h3>
    <ul>
        <li>Video streaming can consume significant bandwidth</li>
        <li>Consider implementing rate limiting for external clients</li>
        <li>Use a CDN for large-scale video distribution</li>
    </ul>
    <h3 id="processing">Processing</h3>
    <ul>
        <li>Video thumbnail generation can be CPU-intensive</li>
        <li>Consider offloading video processing to a separate service</li>
        <li>Limit concurrent upload operations if needed</li>
    </ul>
    <h2 id="troubleshooting">Troubleshooting</h2>
    <h3 id="videos-not-loading">Videos Not Loading</h3>
    <ol>
        <li>Check that the video file exists on the server</li>
        <li>Verify the video format is supported</li>
        <li>Check browser console for error messages</li>
        <li>Ensure your authentication token is valid</li>
        <li>Verify the file permissions on the video files</li>
    </ol>
    <h3 id="upload-issues">Upload Issues</h3>
    <ol>
        <li>Check the URL is accessible from the server</li>
        <li>Verify the video format is supported</li>
        <li>Check the server logs for error messages</li>
        <li>Ensure sufficient disk space is available</li>
        <li>Verify the maximum file size limit</li>
    </ol>
    <h3 id="streaming-issues">Streaming Issues</h3>
    <ol>
        <li>Check that HTTP Range requests are supported</li>
        <li>Verify the MIME type is correctly set</li>
        <li>Check the authentication headers</li>
        <li>Test with different video players or browsers</li>
    </ol>
    <h2 id="integration-examples">Integration Examples</h2>
    <h3 id="embedding-videos-in-web-pages">Embedding Videos in Web Pages</h3>
    <pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;Video Player&lt;/title&gt;
  &lt;style&gt;
    .video-container {
      position: relative;
      width: 100%;
      padding-bottom: 56.25%; /* 16:9 aspect ratio */
    }
    
    .video-container video {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
    }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;div class="video-container"&gt;
    &lt;video controls id="video-player"&gt;
      Your browser does not support the video tag.
    &lt;/video&gt;
  &lt;/div&gt;
  
  &lt;script&gt;
    // Function to load a video with authentication
    function loadVideo(videoId, token) {
      const video = document.getElementById('video-player');
      const videoUrl = `http://your-server-ip:11002/videos/${videoId}`;
      
      fetch(videoUrl, {
        headers: {
          'Authorization': `Bearer ${token}`
        }
      })
      .then(response => {
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        return response.blob();
      })
      .then(blob => {
        const url = URL.createObjectURL(blob);
        video.src = url;
      })
      .catch(error => {
        console.error('Error loading video:', error);
      });
    }
    
    // Load the video when the page loads
    document.addEventListener('DOMContentLoaded', () => {
      const videoId = 'your-video-id';
      const token = 'your-jwt-token';
      loadVideo(videoId, token);
    });
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>
    <h3 id="creating-a-video-gallery">Creating a Video Gallery</h3>
    <pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html&gt;
&lt;head&gt;
  &lt;title&gt;Video Gallery&lt;/title&gt;
  &lt;style&gt;
    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
      gap: 20px;
    }
    
    .video-item {
      border: 1px solid #ddd;
      border-radius: 5px;
      overflow: hidden;
    }
    
    .video-thumbnail {
      width: 100%;
      height: 180px;
      object-fit: cover;
    }
    
    .video-info {
      padding: 10px;
    }
    
    .video-title {
      font-weight: bold;
      margin-bottom: 5px;
    }
    
    .video-meta {
      font-size: 0.8em;
      color: #666;
    }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body&gt;
  &lt;h1&gt;Video Gallery&lt;/h1&gt;
  &lt;div class="gallery" id="video-gallery"&gt;
    &lt;!-- Videos will be loaded here --&gt;
  &lt;/div&gt;
  
  &lt;script&gt;
    // Function to load the video gallery
    async function loadVideoGallery(token) {
      try {
        const response = await fetch('http://your-server-ip:11002/videos', {
          headers: {
            'Authorization': `Bearer ${token}`
          }
        });
        
        if (!response.ok) {
          throw new Error('Failed to load videos');
        }
        
        const data = await response.json();
        const gallery = document.getElementById('video-gallery');
        
        data.videos.forEach(video => {
          const item = document.createElement('div');
          item.className = 'video-item';
          
          item.innerHTML = `
            &lt;img src="http://your-server-ip:11002${video.thumbnail}" alt="${video.title}" class="video-thumbnail"&gt;
            &lt;div class="video-info"&gt;
              &lt;div class="video-title"&gt;${video.title}&lt;/div&gt;
              &lt;div class="video-meta"&gt;
                Duration: ${formatDuration(video.duration)} | 
                Size: ${formatFileSize(video.size)} | 
                Uploaded: ${new Date(video.uploadedAt).toLocaleDateString()}
              &lt;/div&gt;
            &lt;/div&gt;
          `;
          
          item.addEventListener('click', () => {
            playVideo(video.id, token);
          });
          
          gallery.appendChild(item);
        });
      } catch (error) {
        console.error('Error loading video gallery:', error);
      }
    }
    
    // Function to play a video
    function playVideo(videoId, token) {
      // Implement video playback logic
      window.open(`video-player.html?id=${videoId}`, '_blank');
    }
    
    // Helper functions
    function formatDuration(seconds) {
      const minutes = Math.floor(seconds / 60);
      const remainingSeconds = seconds % 60;
      return `${minutes}:${remainingSeconds.toString().padStart(2, '0')}`;
    }
    
    function formatFileSize(bytes) {
      const units = ['B', 'KB', 'MB', 'GB'];
      let size = bytes;
      let unitIndex = 0;
      
      while (size >= 1024 && unitIndex < units.length - 1) {
        size /= 1024;
        unitIndex++;
      }
      
      return `${size.toFixed(1)} ${units[unitIndex]}`;
    }
    
    // Load the gallery when the page loads
    document.addEventListener('DOMContentLoaded', () => {
      const token = 'your-jwt-token';
      loadVideoGallery(token);
    });
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;</code></pre>