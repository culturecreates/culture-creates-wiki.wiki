<html><head></head><body>
<p>This page documents the automated backup process for the Artsdata core graph (<code>http://kg.artsdata.ca/core</code>) stored in GraphDB, and how to restore from a backup if needed.</p>
<hr>
<h2>Overview</h2>

  |  
-- | --
What is backed up | Named graph http://kg.artsdata.ca/core from the artsdata repository
GraphDB instance | db.artsdata.ca (production)
Frequency | Daily
Format | Turtle-star (.ttls), gzip compressed (.ttls.gz)
Storage | AWS S3 — bucket artsdata-graphdb-backups, region ca-central-1
Automation | GitHub Actions workflow

<h3>Workflow</h3>
<p>[backup-artsdata-core-graph.yml](https://github.com/culturecreates/graphdb-docker-compose/blob/main/.github/workflows/backup-artsdata-core-graph.yml)</p>
<h3>Schedule</h3>
<p>Runs daily at <strong>6:00 AM UTC</strong> via cron. Can also be triggered manually via <code>workflow_dispatch</code>.</p>
<h3>Manual trigger</h3>
<p>When triggering manually via <code>workflow_dispatch</code>, you must provide the <code>graphdb_host</code> input:</p>
<ul>
<li><code>db.artsdata.ca</code> — for production (this is default for the scheduled cron)</li>
</ul>
<hr>
<h2>Restore Process</h2>
<p>To restore the core graph from a backup:</p>
<p><strong>Step 1 — Download the backup file from S3</strong></p>
<p>Go to AWS S3 console → <code>artsdata-graphdb-backups</code> → <code>daily/</code> or <code>monthly/</code> → download the desired <code>.ttls.gz</code> file.</p>
<p>Or via AWS CLI:</p>
<pre><code class="language-bash">aws s3 cp s3://artsdata-graphdb-backups/daily/2026-03-13-artsdata-core.ttls.gz .
</code></pre>
<p><strong>Step 2 — Decompress the file</strong></p>
<pre><code class="language-bash">gunzip 2026-03-13-artsdata-core.ttls.gz
# produces: 2026-03-13-artsdata-core.ttls
</code></pre>
<p><strong>Step 3 — Import into GraphDB</strong></p>
<p>In the GraphDB Workbench:</p>
<ol>
<li>Go to <strong>Import</strong> → <strong>Upload RDF files</strong></li>
<li>Select the <code>.ttls</code> file</li>
<li>Set the <strong>Target graph</strong> to <code>http://kg.artsdata.ca/core</code></li>
<li>Import</li>
</ol>
<p>Or via curl:</p>
<pre><code class="language-bash">curl -X POST \
  "https://db.artsdata.ca/repositories/artsdata/statements" \
  -H "Content-Type: text/x-turtlestar" \
  -G --data-urlencode "context=&lt;http://kg.artsdata.ca/core&gt;" \
  --data-binary @2026-03-13-artsdata-core.ttls
</code></pre>
<blockquote>
<p><strong>Note:</strong> Always specify <code>http://kg.artsdata.ca/core</code> as the target graph when restoring. The backup file contains only the triples — the named graph context is not embedded in the file itself.</p>
</blockquote>
<hr>
<h2>Notes</h2>
<ul>
<li>The backup uses the GraphDB <strong>statements API</strong> — no server-side access or GraphDB admin credentials are required. The endpoint is publicly accessible.</li>
<li>The file format is <strong>Turtle-star</strong> (<code>.ttls</code>), which supports RDF-star but does not preserve named graph context inside the file. This is intentional — the graph is always restored explicitly into <code>http://kg.artsdata.ca/core</code>.</li>
<li>Compression via <code>gzip</code> reduces file size by approximately 70–80%.</li>
<li>The IAM user used for S3 access has minimal permissions: <code>PutObject</code>, <code>GetObject</code>, <code>ListBucket</code>, <code>DeleteObject</code> scoped to <code>artsdata-graphdb-backups</code> only.</li>
</ul></body></html>