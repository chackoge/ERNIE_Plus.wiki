== Installation ==
=== RHEL / Fedora Linux family ===

# Install [[Java-Recipes#OpenJDK_11_LTS|OpenJDK Java 11]]
# Install Neo4j
```Bash
sudo rpm --import http://debian.neo4j.com/neotechnology.gpg.key
{ cat <<'HEREDOC'
[neo4j]
name=Neo4j RPM Repository
baseurl=http://yum.neo4j.com/stable
enabled=1
gpgcheck=1
HEREDOC
} | sudo tee /etc/yum.repos.d/neo4j.repo
sudo yum install -y neo4j
```

=== Windows ===

In order to install Neo4j as a Windows service you need to follow these steps:
# Get a ZIP distribution and unzip to a Neo4j home folder. [https://github.com/neo4j/neo4j/issues/1900 Avoid using spaces in this folder's name] (always a good idea).
# Install JDK 8. Neo4j service installer as of 2.2.4 still complains about JDK 8, but [https://github.com/neo4j/neo4j/issues/4581 Neo4j officially supports JDK 8 since 2.2.2]. Set JAVA_HOME in environment system variables.
# <code>Admin prompt> bin\Neo4jInstaller.bat install</code>
# If you used an installer then {Neo Home} = <code>%APPDATA%\Neo4j Community</code>:

== Configuration ==

Update Neo4j config file at (Linux) <code>/etc/neo4j/neo4j.conf</code>:
# In order to use non-default data location and/or database, define:
#* <code>dbms.directories.data</code>: data location
#* <code>dbms.default_database</code>: a DB to connect to by default. This is the only DB the Community Edition can load. It will be created on service start if it does not exist using <code>{dbms.directories.data}/databases/{DB_NAME}</code> + <code>{dbms.directories.data}/transactions/{DB_NAME}</code> directories.
# Disable <code>dbms.directories.import</code>.
#* ''This setting constrains all <code>LOAD CSV</code> import files to be under this directory, which is usually not needed.''
#* ''<code>LOAD CSV</code> failed to work in Neo4j 3.3.2 with this option enabled.''
# Set/uncomment <code>dbms.connectors.default_listen_address=0.0.0.0</code> and open HTTP port defined in <code>dbms.connector.http.listen_address</code> on your firewall
# If you're not planning to use SSL, set <code>dbms.connector.https.enabled=false</code>

* The initial admin credentials: <code>neo4j/neo4j</code> are forced to be changed on the first login
* In Neo4j Community Edition, all users are superusers. Create user accounts via:
```Cypher
CREATE USER {user}
SET PLAINTEXT PASSWORD '{password}'
SET PASSWORD CHANGE NOT REQUIRED;
```
* You can disable authorization entirely via <code>dbms.security.auth_enabled=false</code> and connect with empty credentials.

== Operations ==

* The default DB in Neo4j 4+ gets created on start if it doesn't exist in <code>{dbms.directories.data}/databases/{DB name}</code>.

=== Data Deletion ===

* <code>DROP DATABASE</code> is available in the Enterprise Edition only
* You can remove all Neo4j data: stop the service then <code>rm -rf {dbms.directories.data}</code>
* To remove a single DB: stop the service then <code>rm -rf {dbms.directories.data}/databases/{DB name} {dbms.directories.data}/transactions/{DB name}</code>. The DB should be removed from the DB list.

=== RHEL / Fedora Linux family ===

* Start Neo4j and enable service:
```Bash
sudo systemctl enable neo4j
sudo systemctl start neo4j
```
* Restart: <code>sudo systemctl restart neo4j</code>
* Log tail monitoring: <code>journalctl -f --unit=neo4j</code>
* Full log: <code>journalctl --unit=neo4j</code>

== Plug-ins ==

Installation:
# Download release JARs and copy it to the Neo4j plug-in directory (<code>dbms.directories.plugins</code>=<code>/var/lib/neo4j/plugins</code> on Red Hat/CentOS Linux)
#* WARNING: Plug-ins must be compatible with the Neo4j major version. They are versioned correspondingly, with the first two numbers corresponding to the Neo4j version.
# Set <code>dbms.security.procedures.unrestricted=algo.*,apoc.*</code> in the Neo4j config file
# Restart Neo4j

Recommended plug-ins:
* [https://github.com/neo4j-contrib/neo4j-apoc-procedures Awesome Procedures On Cypher]: 400+ UDFs and procedures including calculation of a variety of important graph metrics
** Add to Neo4j config:
```
#********************************************************************
# Plug-in configuration: APOC
#********************************************************************
apoc.export.file.enabled=true

# Allow exporting anywhere in the file system (subject to `neo4j` user permissions)
apoc.import.file.use_neo4j_config=false
```
* [https://neo4j.com/download-center/ Neo4j Graph Data Science]: calculation of a variety of important graph metrics. These algorithms might be better optimized than in APOC.

== Neo4j UI ==

* Neo4j Graph tab in UI is based on D3.js visualization framework. Whether a graph is rendered or not is determined in Neo4j 3 by returning both nodes in the relationships. Keep in mind that <code>RETURN </code>For example:
```Cypher
// Top nodes by PageRank and their first-generation relationships
MATCH (t)
WITH t
ORDER BY t.pagerank DESC
LIMIT 3
MATCH (t)--(n)
RETURN *;
```
* Neo4j 2 requests additional data if needed via a second 

== Indexing ==

* See [https://neo4j.com/docs/cypher-manual/current/query-tuning/ Neo4j Cypher Manual - Query tuning] for the background
* Regular schema (node/property) indexes should be created on all key node properties via Cypher. For example:
```Cypher
CREATE INDEX ON :ClinicalTrial(clinical_trial_id);
CREATE INDEX ON :ClinicalGuideline(silverchair_id); 
CREATE INDEX ON :Paper(pmid);
CREATE INDEX ON :Patent(patent_id);
CREATE INDEX ON :Project(appl_id);
CREATE INDEX ON :Project(core_project_num);
CREATE INDEX ON :Project(admin_ic);
CREATE INDEX ON :Person(person_id);
CREATE INDEX ON :CoreProject(core_project_num);
CREATE INDEX ON :User(login_id);
CREATE INDEX ON :Trace(trace_id);
```
* Make sure to use node types in your queries. Omitting node type would kill an index.
* You can use [https://neo4j.com/docs/cypher-manual/current/schema<code>CALL db.indexes</code>] or <code>:schema</code> to list existing indexes

* Setting up full-text indexes via a legacy auto-index requires these steps:
: 1. In <code>neo4j.properties</code> set:
```
#Enable auto-indexing for nodes, default is false.
node_auto_indexing=true

# The node property keys to be auto-indexed, if enabled.
node_keys_indexable=title,project_title 
```
: 2. POST request to <code><nowiki>{{Legacy Endpoint}}/index/node</nowiki></code> where Legacy Endpoint is for example: http://win-g6llogi5uk9.tysons.nps.nete.com:7474/db/data
```JSON
{
  "name" : "node_auto_index",
  "config" : {
    "type" : "fulltext",
    "provider" : "lucene"
  }
}
```
: 3. If you already have data in Neo4j, index it via trivial Cypher update, e.g.
```Cypher
// Reindex data with Auto-Index
// ReTRACE DB: 8m:49s
MATCH (n)
WHERE has(n.title)
SET n.title=n.title;

// ReTRACE DB: 8m:22s
MATCH (n)
WHERE has(n.project_title)
SET n.project_title=n.project_title;
```
:* See [http://jexp.de/blog/2014/03/full-text-indexing-fts-in-neo4j-2-0/ Full-Text-Indexing (FTS) in Neo4j 2.0] for more details

== Cypher ==
=== Loops ===

* <code>UNWIND collection AS elem</code> can be used to produce a result set to iterate over.
* <code>FOREACH (value IN collection | statement)</code> could be used to iterate over a collection and execute a write statement. It has some limitations. e.g. can't use <code>MATCH</code> in the statement.
* In order to loop through (repeat) a Cypher query multiple times, you can use APOC procedures, e.g. <code>apoc.periodic.iterate()</code>, which can be used for a sequentical or a parallel execution:
```Cypher
// The Hunger method: 10 swaps
CALL apoc.periodic.iterate(
  "UNWIND range(1, 10) AS i RETURN *",
  "// Retrieve a random relationship
  MATCH (u)-[r1:REL]->(v)
   WITH * ORDER BY rand() LIMIT 1
  // Retrieve a second random relationship that is eligible for swapping
  MATCH (x)-[r2:REL]->(y)
   WHERE u <> x AND v <> y
   AND NOT exists((u)-[:REL]->(x))
   AND NOT exists((v)-[:REL]->(y))
   WITH * ORDER BY rand() LIMIT 1
  // Execute the swap
  DELETE r1, r2
  CREATE (u)-[:REL]->(y)
  CREATE (x)-[:REL]->(v)",
  {}
)

// The Hunger method: x swaps (per # of relationships)
// Assumes all relationships of the same type
CALL apoc.periodic.iterate(
  "MATCH ()-[r]->() RETURN r",
  "// Retrieve a random relationship
  MATCH (u)-[r1]->(v)
  WITH *
  ORDER BY rand()
  LIMIT 1
  // Retrieve a second random relationship that is eligible for swapping
  MATCH (x)-[r2]->(y)
  WHERE x <> u AND y <> v
    AND NOT exists((u)-->(y))
    AND NOT exists((x)-->(v))
  WITH *
  ORDER BY rand()
  LIMIT 1
  // Execute the swap
  DELETE r1, r2
  WITH *
  CALL apoc.create.relationship(u, type(r1), {}, y) YIELD rel
  WITH x, r1, v, rel AS nr1
  CALL apoc.create.relationship(x, type(r1), {}, v) YIELD rel
  RETURN nr1, rel AS nr2",
  {}
);
```

=== Dynamic Relationship Types ===

* Cypher supports creating hard-coded relationship types only, but you can [https://markhneedham.com/blog/2016/10/30/neo4j-create-dynamic-relationship-type/ use APOC to specify them dynamically]. Note that <code>YIELD rel</code> is required in <code>CALL apoc.create.relationship(n1, rel_type, {}, n2) YIELD rel</code>.

==== Paths ====

* <code>shortestPath()</code> function returns a hitlist of paths for each match of a pattern. Hence, if your pattern is between node sets A and B, you would get size(A) x size(B) results. If you are interested in an overall shortest path between two node sets, you can compute it by using <code>LIMIT</code>. For example:
```Cypher
MATCH p=shortestPath((a {publication_year: 2016})-[*..4]->(b {publication_year: 1992}))
RETURN length(p), p
ORDER BY length(p)
LIMIT 1
```
* List predicates could be used to query path nodes when paths have indeterminate length. For example:
```Cypher
// The number of shortest paths between all A-->B node pairs containing at least one NIDA supported node
MATCH p=allShortestPaths((a {publication_year: 2016})-[*..4]->(b {publication_year: 1992}))
WITH p
WHERE any(x in nodes(p) WHERE x.nida_support)
RETURN count(p)

// The number of shortest paths between all A-->B node pairs containing neither NIDA nor Other HHS supported nodes
MATCH p=allShortestPaths((a {publication_year: 2016})-[*..4]->(b {publication_year: 1992}))
WITH p
WHERE none(x in nodes(p) WHERE x.nida_support OR x.other_hhs_support)
RETURN count(p)
```
* shortestPath() and allShortestPaths() work only on simple patterns containing no more than one relationship (which could be of indeterminate length).
* Filtered shortestPath() and allShortestPaths(), for example, for paths going through particular nodes, could be queried in one of two ways:
** Option 1. Using <code>WITH path</code>: query set of overall shortest paths, which then is filtered using a condition. This tends to be orders of magnitude faster than:
** Option 2. No <code>WITH path</code>: shortest paths among filtered paths.
** Examples:
```Cypher
// Shortest paths passing through at least one other_hhs_support node from startref2 to endref (count, avg length)
// 21.3s
MATCH p = allShortestPaths((a {endpoint: 'startref2'})-[*]->(b {endpoint: 'endref'}))
WITH p
  WHERE any(x IN nodes(p)
    WHERE x.other_hhs_support)
RETURN count(p), avg(length(p));
// 945, 5.72

// Shortest paths among those that pass through at least one nida_support node from startref2 to endref
// >17h
MATCH p = allShortestPaths((a {endpoint: 'startref2'})-[*]->(b {endpoint: 'endref'}))
  WHERE any(x IN nodes(p)
    WHERE x <> a AND x <> b AND x.nida_support)
UNWIND nodes(p) AS path_node
WITH DISTINCT path_node AS n
RETURN apoc.agg.statistics(n.pagerank);
```

== Query Tuning ==

Cypher performance can vary even more than SQL performance does. To tune your queries:

# Review [https://neo4j.com/docs/operations-manual/current/performance/ Neo4j docs advice] on memory and system tuning
# [[Neo4j-Recipes#Indexing|Create and use indexes]] relevant to your queries
# Replace subqueries in SQL with matching complex patterns and/or using multiples <code>MATCH</code>-es combined with <code>WITH</code> clauses. Use <code>WITH</code> to pass only data needed from matches in one part of a complex query down to other pаrts
# Pass primitive values (such as node keys) rather than nodes themselves in WITH
# Keep in mind that Cypher would do [https://neo4j.com/docs/cypher-manual/current/functions/aggregating/ aggregation (grouping)] and selecting distinct nodes in patterns implicitly where SQL would not
# Use [https://neo4j.com/docs/cypher-manual/current/query-tuning/ profiling of queries] to identify bottlenecks

== REST API ==

* Each Cypher statement should be joined into one line because JSON does not support multi-line values
* In order to retrieve data as a graph in a single call, it is recommended to return a graph result type with all matched relationships collected via <code>collect()</code>-s.
** ''If you don't collect relationships or nodes, REST API might return several disjointed graphs''
** ''It is sufficient to return collected relationships only while skipping connected nodes since REST API would return connected nodes in the resulting graph automatically''
** ''Collection is not required in Cypher queries executed in Neo4j UI. Neo4j uses the same REST API in its UI. However, Neo4j UI issues two requests: the first one for the main Cypher query and the second one to retrieve details of matched notes and relationships.''
** ''Attempt to collect relationships via <code>relationship()</code>-s results in disjointed graphs.''
** Example: Cypher query to retrieve the first-degree network of a node set. It is optimized for REST API in its RETURN clause (note that all nodes are omitted). The statement is shown on multiple lines for readability.
```JSON
{
  "statements" : [ {
    "statement" : "MATCH (cp:CoreProject)-[cp_p:Includes]-(pr:Project), (pa:Paper) 
WHERE pr.appl_id IN ['8765712','8803278','8808953','8825396','8836669','8846540'] AND
pa.pmid IN ['25281737','25385865', '25569228','25576191','25583723','25646757','25769928','25883390','25897900'] 
OPTIONAL MATCH (cp)-[r1]-(n1) 
OPTIONAL MATCH (pa)-[r2]-(n2)-[r3:Includes*0..1]-(:Project)
RETURN collect(cp_p), collect(pa), collect(r1), collect(r2), collect(r3)",
    "resultDataContents" : [ "graph" ]
  } ]
}
```
* Neo4j documentation [http://neo4j.com/docs/stable/rest-api-streaming.html recommends using HTTP header to enable streaming], but there is [https://github.com/RonB/angular-oboe/issues/2 information that streaming is turned on by default] thus making use of a custom header unnecessary.

== Cypher Shell ==

Cypher Shell CLI can be used to:
* Execute long-running Cypher queries and prevent disconnections.
* Execute batches of Cypher queries. Make sure to pass batches via <code>stdin</code> rather than in a string, e.g.:
```Bash
cypher-shell <<'HEREDOC'
// Calculate and store PageRank
CALL algo.pageRank()
YIELD nodes, iterations, loadMillis, computeMillis, writeMillis, dampingFactor, write, writeProperty;

// Calculate and store Betweenness Centrality
CALL algo.betweenness(null, null, {writeProperty: 'betweenness'})
YIELD nodes, minCentrality, maxCentrality, sumCentrality, loadMillis, computeMillis, writeMillis;

// Calculate and store Closeness Centrality
CALL algo.closeness(null, null, {writeProperty: 'closeness'})
YIELD nodes, loadMillis, computeMillis, writeMillis;"

// Indexes would be created even if there are no nodes with these properties
CREATE INDEX ON :Publication(endpoint);
CREATE INDEX ON :Publication(nida_support);
CREATE INDEX ON :Publication(other_hhs_support);
HEREDOC
```

== ETL ==
=== Data Import ===

The major options are:
# [https://neo4j.com/docs/operations-manual/current/tutorial/neo4j-admin-import/ Neo4j Admin Import (Bulk Import)] tool can be used to create a new DB from CSV files: see below.
# Load data directly from a JDBC source DB using the [https://github.com/neo4j-contrib/neo4j-apoc-procedures APOC plug-in]. SQL is used to produce resultset(s) that are then merged to Neo4j DB using Cypher. See [https://neo4j-contrib.github.io/neo4j-apoc-procedures/#_load_jdbc APOC docs].

Other options:
# [http://neo4j.com/docs/developer-manual/current/cypher/clauses/load-csv LOAD] in Cypher over Web GUI, command line or RESTful API can be used to load individual CSV files and merge results into a Neo4j DB
#* Here is a [http://stephanefrechette.com/importing-adventureworks-data-into-neo4j step-by-step example] for Cypher LOAD
# [http://neo4j.com/docs/developer-manual/current/#driver-manual-index Native client drivers for C#, Java, JavaScript or Python] can be used to program a custom ETL process
# [http://neo4j.com/blog/importing-data-into-neo4j-the-spreadsheet-way/ Spreadsheet generating individual Cypher statements]
# Using third-party Neo4j JDBC drivers: [https://github.com/larusba/neo4j-jdbc by LARUS], [https://github.com/neo4j-contrib/neo4j-jdbc by jex] with traditional ETL tools. See more info on JDBC connectivity [http://neo4j.com/blog/cypher-jdbc-tools-testing-results/ here].
# Using [http://neo4j.com/blog/loading-sql-neo4j-like-magic neo4apis-activerecord Ruby gem]: most suitable for ActiveRecord-compatible Ruby backend DBs and bulk DB schema imports

==== Neo4j Admin Import (Bulk Import) Tool ====

* [https://neo4j.com/docs/operations-manual/current/tutorial/neo4j-admin-import/ The Import Tool] can be used to create a new DB from a dataseet of CSV files. It is very fast. For example, for an iRePORT PoC dataset of 521,565 nodes, 108,248 edges, 2,302,756 properties the ETL process took:
*# CSV Export: 22m:44s
*# Running Import Tool: 3.8s-4.2s
* The tradeoff is an extremely fast performance, but a) creation of a new DB every time and b) rigid requirements on CSVs. If you can export the entire Neo4j data set in CSVs, the speed is usually worth a trade-off.
* In Neo4j 4+ Community Edition, the new DB has to be set as the default DB and the <code>neo4j</code> service has to be restarted to switch to the new default DB
* All node and edge properties are converted to strings unless you [https://neo4j.com/docs/operations-manual/current/tools/neo4j-admin/neo4j-admin-import/#import-tool-header-format-properties specify a column type in the CSV headers].
** You can't specify both non-string column type and <code>:ID</code> in CSV headers. In order to use integer ids, use command-line option <code>--id-type INTEGER</code>.

===== (Linux) Executing User Account =====

The Import Tool is designed to be be run under the <code>neo4j</code> user. Here is an example command:
```Bash
sudo -u neo4j neo4j-admin import "--nodes=${NODE_LABEL}=${NODES_FILE}" --id-type=INTEGER \
    "--relationships=${EDGE_LABEL}=${EDGES_FILE}" --database=${DB_NAME} --report-file=/dev/null --verbose
```

On systems with limited <code>sudo</code>, you can grant privileges to the <code>neo4j</code> group and run bulk import as a member:
* <code>sudo chmod -R g+w /etc/neo4j /var/log/neo4j "${DB_DIR}"</code> where <code>DB_DIR</code> = <code>{dbms.directories.data}</code> (from <code>/etc/neo4j/neo4j.conf</code>)
* After import succeeds, grant the group privileges:
```Bash
chgrp -R neo4j "${DB_DIR}/databases/${DB_NAME}" "${DB_DIR}/transactions/${DB_NAME}"
chmod -R g+w "${DB_DIR}/databases/${DB_NAME}" "${DB_DIR}/transactions/${DB_NAME}"
```
* To switch to a new DB, grant the executing user ability to restart <code>neo4j</code> service under <code>sudo</code> or, alternatively, [[Unix-Recipes#Allow_system_actions_without_sudo|without sudo (via Polkit)]]

=== Data Export ===

* Use [https://neo4j.com/docs/labs/apoc/current/export/csv APOC CSV export]. For example: 
```Cypher
CALL apoc.export.csv.query("RETURN 'a b\" c' AS foo, 42 AS bar;", '/tmp/test.csv', {})
```

```Cypher
// You can pass bind parameters to the query
CALL apoc.export.csv.query(
  'WITH $scp AS scp
  RETURN *',
  '/tmp/test.csv',
  {params: {scp: 12345}}
);
```
* Neo4j browser UI supports export to PNG and SVG (Graph tab) and CSV (Table, Text and Code tabs).
** [ ] TODO report. If you have problems with exporting large (> 1000 rows) hitlists to CSV in Chrome for Mac, try to do it in Safari.
* <code>cypher-shell --format plain</code> produces CSV-like output, however it has a couple of deviations from the CSV standard:
*# Extra spaces between columns
*# Escaping quotes with <code>\</code>