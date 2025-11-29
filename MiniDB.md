<h1 id="minidb">MiniDB – Lightweight Indexed Binary Database</h1>

<p>
MiniDB is a fast and lightweight database system built for UltimateServer.
It stores serialized objects inside a single binary database file and maintains an index
for instant lookups. Each entry is accessible by a unique string key, making MiniDB ideal
for storing user accounts, server settings, tokens, and other small data objects.
</p>

<h2 id="how-it-works">How MiniDB Works</h2>
<p>
MiniDB uses two files:
</p>

<ul>
    <li><code>server.mdb</code> – binary file containing all stored objects</li>
    <li><code>mdb.index</code> – text file containing lookup information</li>
</ul>

<p>Each entry in the index contains:</p>
<ul>
    <li><strong>Offset</strong> – position of the object in <code>server.mdb</code></li>
    <li><strong>Length</strong> – total byte length of the object chunk</li>
    <li><strong>TypeName</strong> – the type the object was serialized as</li>
</ul>

<p>
Objects are serialized using <code>DataContractSerializer</code> and stored as:
</p>

<pre><code>[4-byte length prefix][object binary data]</code></pre>

<h2 id="starting-stopping">Starting & Stopping MiniDB</h2>

<p>MiniDB must be started before use:</p>

<pre><code class="language-csharp">
await miniDB.Start();
</code></pre>

<p>Before shutdown, save the index:</p>

<pre><code class="language-csharp">
await miniDB.Stop();
</code></pre>

<h2 id="inserting-data">Inserting Data</h2>

<p>
To store any object, call <code>InsertDataAsync&lt;T&gt;</code> with a unique key.
</p>

<pre><code class="language-csharp">
var adminUser = new User {
    Username = "Admin",
    Role = "Administrator",
    CreatedAt = DateTime.UtcNow
};

await MiniDB.InsertDataAsync("admin-username", adminUser);
</code></pre>

<p>
This stores the object inside <code>server.mdb</code> and writes an index entry to <code>mdb.index</code>.
</p>

<h2 id="getting-data">Reading Data</h2>

<p>
Retrieve data by specifying both the key and the expected type:
</p>

<pre><code class="language-csharp">
User? admin = await MiniDB.GetDataAsync<User>("admin-username");

if (admin != null)
    Console.WriteLine($"Loaded admin: {admin.Username}");
</code></pre>

<p>
MiniDB automatically:
</p>
<ul>
    <li>Reads the index entry</li>
    <li>Jumps to the object location in the database</li>
    <li>Deserializes the bytes back into the requested C# type</li>
</ul>

<p><strong>Important:</strong> Type must match what was originally stored, or MiniDB throws a type mismatch error.</p>

<h2 id="deleting-data">Deleting Data</h2>

<p>
To delete an entry:
</p>

<pre><code class="language-csharp">
await MiniDB.DeleteAsync("admin-username");
</code></pre>

<p>
This removes the index entry (but does not shrink the database file).
</p>

<h2 id="api-summary">MiniDB API Summary</h2>

<pre><code class="language-csharp">
// Start and load index
Task Start();

// Save index and stop
Task Stop();

// Insert or replace an item
Task InsertDataAsync<T>(string key, T obj);

// Retrieve an item
Task<T?> GetDataAsync<T>(string key);

// Delete an item
Task DeleteAsync(string key);
</code></pre>

<h2 id="serialization">Serialization Notes</h2>

<ul>
    <li>Objects must be serializable by <code>DataContractSerializer</code></li>
    <li>Support for complex nested objects</li>
    <li>Store-as-single-chunk structure makes access O(1)</li>
    <li>Deleting does not reclaim space (compaction can be added later)</li>
</ul>

<h2 id="limitations">Limitations</h2>
<ul>
    <li>Not designed for millions of entries</li>
    <li>No automatic compaction (database can grow over time)</li>
    <li>Stored types cannot change without breaking deserialization</li>
    <li>Concurrency is limited by file locks</li>
</ul>

<h2 id="best-practices">Best Practices</h2>
<ul>
    <li>Use readable, unique keys (e.g. <code>user-admin</code>, <code>config-server</code>)</li>
    <li>Always call <code>Start()</code> at server boot and <code>Stop()</code> at shutdown</li>
    <li>Avoid storing extremely large objects</li>
    <li>Keep your data models consistent to avoid type mismatch errors</li>
</ul>
