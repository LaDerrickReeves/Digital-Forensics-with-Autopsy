<h1>Digital Forensics with Autopsy (Evidence Analysis & Recovery)</h1>

<h2>Description</h2>
<p>
In this lab, I used the Autopsy digital forensics tool to create a case, analyze a forensic disk image, recover deleted files, and generate an investigation report. I explored file systems, identified evidence artifacts, and applied forensic tagging techniques to support an investigation workflow.
</p>

<h2>Technologies & Tools</h2>
<ul>
  <li>Autopsy (Digital Forensics Tool)</li>
  <li>Disk Image Analysis (.E01 format)</li>
  <li>Windows OS Virtual Machine</li>
  <li>File System Analysis (FAT32 / Linux)</li>
  <li>Digital Evidence Tagging</li>
</ul>

<h2>Key Skills Demonstrated</h2>
<ul>
  <li>Creating and managing forensic cases</li>
  <li>Loading and analyzing disk image evidence</li>
  <li>Exploring file systems across multiple OS types</li>
  <li>Recovering and identifying deleted files</li>
  <li>Analyzing system artifacts and logs</li>
  <li>Tagging and documenting digital evidence</li>
  <li>Generating forensic investigation reports</li>
</ul>

<h2>Lab Walkthrough</h2>

<p align="center">
<b>1. Creating a New Case in Autopsy</b><br/>
I launched Autopsy, created a new case, configured case details, and prepared the environment for forensic analysis.
</p>

<pre>
Open Autopsy
Click "New Case"
Enter Case Name: 8032021001
Set base directory
Add investigator details:
Name: Will Smith
Notes: SD card evidence inspection
</pre>

<p align="center">
<b>2. Loading Evidence Image</b><br/>
I imported a forensic disk image file (.E01 format) and configured ingest modules for automated analysis.
</p>

<pre>
Select "Disk Image or VM File"
Browse and select: sd_card.E01
Keep default ingest settings
Start analysis
</pre>

<p align="center">
<b>3. Exploring File Systems</b><br/>
I analyzed multiple partitions, identifying different file systems including Windows (FAT32) and Linux structures.
</p>

<pre>
Expand Data Source
View partitions:
Vol1 (Unallocated)
Vol2 (FAT32)
Vol3 (Linux)
</pre>

<p align="center">
<b>4. Investigating System Artifacts</b><br/>
I explored directories and logs to identify system usage and user activity across different operating systems.
</p>

<pre>
Navigate to:
Vol3 > home > alpine
Open .ash_history (command history)

Check:
etc > motd (system message)
var > log > dmesg (hardware info)
</pre>

<p align="center">
<b>5. Identifying Evidence</b><br/>
I located important files including deleted images and documents that could be used as forensic evidence.
</p>

<pre>
File Views > By Extension > Images
Identify deleted files (.jpg)

Documents > PDF
Review blueprint files
</pre>

<p align="center">
<b>6. Tagging Evidence</b><br/>
I tagged important files as evidence and added comments to document findings.
</p>

<pre>
Right-click file
Add File Tag > New Tag
Tag name: Evidence
Add comment: "This is an example comment"
Apply to multiple files
</pre>

<p align="center">
<b>7. Recovering Deleted Files</b><br/>
I identified deleted files using Autopsy indicators and previewed recovered content.
</p>

<pre>
Look for "X" indicator on files
Preview images and documents
Analyze metadata and timestamps
</pre>

<p align="center">
<b>8. Generating Forensic Report</b><br/>
I created an HTML report summarizing all tagged evidence for investigation documentation.
</p>

<pre>
Click "Generate Report"
Select HTML Report
Header: Case number 8032021001
Include tagged results
Generate and review report
</pre>

<h2>Security Knowledge Applied</h2>
<ul>
  <li>Understood digital evidence handling and forensic workflows</li>
  <li>Analyzed file system artifacts from multiple operating systems</li>
  <li>Identified indicators of deleted or hidden data</li>
  <li>Applied proper documentation through evidence tagging and reporting</li>
</ul>

<h2>Summary</h2>
<p>
This lab strengthened my digital forensics skills by demonstrating how to analyze disk images, recover deleted files, and document evidence using Autopsy. It highlights my ability to perform basic forensic investigations, identify critical artifacts, and generate professional reports for incident response and legal purposes.
</p>
