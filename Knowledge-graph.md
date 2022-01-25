## Module Status
<table>
  <tr><th colspan=2><b>Status</b></th></tr>
  <tr><td><b>Module Owner</b></td><td>Bart Maertens</td></tr>
  <tr><td><b>Module Status</b></td><td>Basics in place, needs cleanup and refactoring</td></tr>
  <tr><td><b>Jira board</b></td><td></td></tr>
</table>

## Module Scope
<table>
  <tr><th colspan=2><b>Problem Definition</b></th></tr>
  <tr><td><b>Problem statement</b></td><td>Build a modular system to onboard metadata about a Hop project, its execution logging, infrastructure and connected systems (git, database schemas etc) into a Neo4j database.</td></tr>
  <tr><td><b>Impact of Problem</b></td><td>Allow project teams to follow how data flows move through an organization and allow the project teams to perform impact analysis.</td></tr>
  <tr><td><b>Brief description of the solution</b></td><td>A modular framework needs to be built to allow data from a variety of sources to be connected in one overarching Neo4j graph. This graph needs to be updated frequently, ideally on each commit, and needs to be run a number of queries for anomaly detection, trends analysis. Based on these queries, on or more alarms may need to be raised. </td></tr>
</table>

## Concept
Data lineage includes the data origin, what happens to it and where it moves over time. Data lineage gives visibility while greatly simplifying the ability to trace errors back to the root cause in a data analytics process.[wikipedia]

* Build lineage graph: 
    * Read metadata from Hop projects, configuration, execution logs and connected systems like RDBMS, Active Directory, git, JIRA, ….
    * Configure the lineage code from other repositories, ideally update on every run of a workflow or pipeline or from a schedule 
* Process lineage results, perform impact analysis:
    * e.g. what happens when a source database table/column is changed
    * raise alarms when needed, provide aggregated trend results