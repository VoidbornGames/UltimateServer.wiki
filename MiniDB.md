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
<li><strong>LastModified</strong> – timestamp of when the record was last updated</li>
</ul>

<p>
Objects are serialized using <code>DataContractSerializer</code> and stored as:
</p>

<pre><code>[4-byte length prefix][object binary data]</code></pre>

<h2 id="configuration">Configuration</h2>

<p>MiniDB can be configured through the <code>MiniDBOptions</code> class:</p>

<pre><code class="language-csharp">
var options = new MiniDBOptions
{
    DatabaseFile = "server.mdb",
    IndexFile = "mdb.index",
    AutoSaveInterval = TimeSpan.FromMinutes(5), // Auto-save every 5 minutes
    AutoSaveThreshold = 100 // Auto-save after 100 operations
};
</code></pre>

<h2 id="starting-stopping">Starting & Stopping MiniDB</h2>

<p>MiniDB must be started before use:</p>

<pre><code class="language-csharp">
await miniDB.Start();
</code></pre>

<p>Before shutdown, save the index and dispose resources:</p>

<pre><code class="language-csharp">
await miniDB.Stop();
// Or if using MiniDB as a resource:
miniDB.Dispose();
</code></pre>

<h2 id="basic-operations">Basic Operations</h2>

<h3 id="inserting-data">Inserting Data</h3>

<p>
To store any object, call <code>InsertDataAsync&lt;T&gt;</code> with a unique key:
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

<h3 id="updating-data">Updating Data</h3>

<p>To update an existing entry or insert if it doesn't exist, use <code>UpsertDataAsync</code>:</p>

<pre><code class="language-csharp">
adminUser.LastLogin = DateTime.UtcNow;
await MiniDB.UpsertDataAsync("admin-username", adminUser);
</code></pre>

<h3 id="getting-data">Reading Data</h3>

<p>
Retrieve data by specifying both the key and the expected type:
</p>

<pre><code class="language-csharp">
User? admin = await MiniDB.GetDataAsync&lt;User&gt;("admin-username");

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

<h3 id="deleting-data">Deleting Data</h3>

<p>
To delete an entry:
</p>

<pre><code class="language-csharp">
await MiniDB.DeleteAsync("admin-username");
</code></pre>

<p>
This removes the index entry (but does not shrink the database file).
</p>

<h2 id="advanced-operations">Advanced Operations</h2>

<h3 id="batch-operations">Batch Operations</h3>

<p>For better performance when working with multiple records, use batch operations:</p>

<pre><code class="language-csharp">
var operations = new List&lt;BatchOperation&gt;
{
    new BatchOperation { Key = "user1", Data = user1, Type = BatchOperationType.Insert },
    new BatchOperation { Key = "user2", Data = user2, Type = BatchOperationType.Upsert },
    new BatchOperation { Key = "old-user", Type = BatchOperationType.Delete }
};

await MiniDB.BatchOperationAsync(operations);
</code></pre>

<h3 id="compaction">Database Compaction</h3>

<p>Rebuilds the database file to remove space from deleted records:</p>

<pre><code class="language-csharp">
await MiniDB.CompactAsync();
</code></pre>

<p>This is a long-running operation and should be called during maintenance periods.</p>

<h3 id="statistics">Database Statistics</h3>

<p>Get database statistics and metrics:</p>

<pre><code class="language-csharp">
var stats = await MiniDB.GetStatsAsync();
Console.WriteLine($"Total entries: {stats.TotalEntries}");
Console.WriteLine($"Database size: {stats.DatabaseFileSize} bytes");
Console.WriteLine($"Read operations: {stats.ReadOperations}");
Console.WriteLine($"Write operations: {stats.WriteOperations}");
</code></pre>

<h3 id="cancellation">Cancellation Support</h3>

<p>All async operations support cancellation tokens:</p>

<pre><code class="language-csharp">
var cts = new CancellationTokenSource();
cts.CancelAfter(TimeSpan.FromSeconds(30));

try {
    await MiniDB.CompactAsync(cts.Token);
} 
catch (OperationCanceledException) {
    Console.WriteLine("Operation was cancelled");
}
</code></pre>

<h2 id="api-summary">MiniDB API Summary</h2>

<pre><code class="language-csharp">
// Lifecycle
Task Start();
Task Stop();
void Dispose();

// Basic operations
Task InsertDataAsync&lt;T&gt;(string key, T obj, CancellationToken cancellationToken = default);
Task UpsertDataAsync&lt;T&gt;(string key, T obj, CancellationToken cancellationToken = default);
Task&lt;T?&gt; GetDataAsync&lt;T&gt;(string key, CancellationToken cancellationToken = default);
Task DeleteAsync(string key, CancellationToken cancellationToken = default);

// Batch operations
Task BatchOperationAsync(IEnumerable&lt;BatchOperation&gt; operations, CancellationToken cancellationToken = default);

// Utility
Task&lt;bool&gt; ContainsKeyAsync(string key, CancellationToken cancellationToken = default);
Task&lt;IEnumerable&lt;string&gt;&gt; GetAllKeysAsync(CancellationToken cancellationToken = default);
Task&lt;DatabaseStats&gt; GetStatsAsync(CancellationToken cancellationToken = default);
Task CompactAsync(CancellationToken cancellationToken = default);
</code></pre>

<h2 id="error-handling">Error Handling</h2>

<p>MiniDB provides specific exception types for different error scenarios:</p>
<ul>
<li><code>MiniDBException</code> – Base exception for all MiniDB errors</li>
<li><code>MiniDBKeyNotFoundException</code> – Thrown when a requested key doesn't exist</li>
<li><code>MiniDBTypeMismatchException</code> – Thrown when the requested type doesn't match the stored type</li>
</ul>

<p>Example error handling:</p>

<pre><code class="language-csharp">
try {
    var user = await MiniDB.GetDataAsync&lt;User&gt;("nonexistent-key");
} catch (MiniDBKeyNotFoundException ex) {
    Console.WriteLine($"Key not found: {ex.Message}");
} catch (MiniDBTypeMismatchException ex) {
    Console.WriteLine($"Type mismatch: {ex.Message}");
} catch (MiniDBException ex) {
    Console.WriteLine($"Database error: {ex.Message}");
}
</code></pre>

<h2 id="serialization">Serialization Notes</h2>

<ul>
<li>Objects must be serializable by <code>DataContractSerializer</code></li>
<li>Support for complex nested objects</li>
<li>Store-as-single-chunk structure makes access O(1)</li>
<li>Deleting does not reclaim space (use compaction to reclaim space)</li>
<li>Each record tracks its last modification time</li>
</ul>

<h2 id="performance">Performance Considerations</h2>

<ul>
<li>ReaderWriterLockSlim allows multiple concurrent reads while ensuring exclusive writes</li>
<li>Batch operations reduce lock contention for bulk operations</li>
<li>Auto-save functionality reduces risk of data loss</li>
<li>Metrics tracking helps identify performance bottlenecks</li>
</ul>

<h2 id="limitations">Limitations</h2>
<ul>
<li>Not designed for millions of entries</li>
<li>Manual compaction required to reclaim space</li>
<li>Stored types cannot change without breaking deserialization</li>
<li>File I/O operations may limit performance under high concurrency</li>
</ul>

<h2 id="best-practices">Best Practices</h2>
<ul>
<li>Use readable, unique keys (e.g. <code>user-admin</code>, <code>config-server</code>)</li>
<li>Always call <code>Start()</code> at server boot and <code>Stop()</code> or <code>Dispose()</code> at shutdown</li>
<li>Avoid storing extremely large objects</li>
<li>Keep your data models consistent to avoid type mismatch errors</li>
<li>Use batch operations when working with multiple records</li>
<li>Monitor database statistics to identify when compaction is needed</li>
<li>Configure auto-save based on your application's durability requirements</li>
<li>Use cancellation tokens for long-running operations like compaction</li>
</ul>
