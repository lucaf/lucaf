<p align="center">
  <img src="assets/head-image-2.png" alt="" width="100%">
</p>

<img align="right" src="https://raw.githubusercontent.com/lucaf/lucaf/metrics/github-stats.svg" alt="GitHub statistics">

<h3>Peripatetic backend engineer</h3>

<p><i>Solvitur ambulando</i></p>

<p>
<a href="https://linkedin.com/in/luca-f-5148692"><img src="https://img.shields.io/badge/LinkedIn-24292f?style=flat-square&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjUgMHoiLz48L3N2Zz4=" alt="LinkedIn"></a>
<a href="https://gitlab.com/lucafilippin"><img src="https://img.shields.io/badge/GitLab-24292f?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab"></a>
<a href="mailto:luca.filippin@gmail.com"><img src="https://img.shields.io/badge/Email-24292f?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<br clear="all">
<br>

### Toolbox

<table align="center">
<tr>
<th align="center">Languages</th>
<th align="center">Infrastructure</th>
<th align="center">Observability &amp; data</th>
</tr>
<tr>
<td align="center"><img src="https://img.shields.io/badge/Go-24292f?style=flat-square&logo=go&logoColor=white" alt="Go"> <img src="https://img.shields.io/badge/Python-24292f?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/C-24292f?style=flat-square&logo=c&logoColor=white" alt="C"> <img src="https://img.shields.io/badge/C%2B%2B-24292f?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"></td>
<td align="center"><img src="https://img.shields.io/badge/Kubernetes-30363d?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"> <img src="https://img.shields.io/badge/Docker-30363d?style=flat-square&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Helm-30363d?style=flat-square&logo=helm&logoColor=white" alt="Helm"> <img src="https://img.shields.io/badge/Jenkins-30363d?style=flat-square&logo=jenkins&logoColor=white" alt="Jenkins"></td>
<td align="center"><img src="https://img.shields.io/badge/Prometheus-424a53?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus"> <img src="https://img.shields.io/badge/Grafana-424a53?style=flat-square&logo=grafana&logoColor=white" alt="Grafana"> <img src="https://img.shields.io/badge/PostgreSQL-424a53?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"></td>
</tr>
</table>


### Open source

<table width="100%">
<tr>
<td width="50%" valign="top">

<h4><a href="https://github.com/lucaf/NTPSync">NTPSync</a> &nbsp;<sub>C · Python</sub></h4>
<p>An NTP client: C library with a Python wrapper, Linux and macOS. It grew out of a
client I wrote for an fNIRS acquisition system that needed several machines agreeing
on time to within a millisecond.</p>

</td>
<td width="50%" valign="top">

<h4><a href="https://github.com/mitchellh/mapstructure/pull/331">Structured decoding errors for mapstructure</a> &nbsp;<sub>Go</sub></h4>
<p>A <code>Namespace</code> type that records the full field path where decoding failed,
with source and destination values and error kinds, so a failure three levels into a
nested config says where it happened.</p>
<details>
<summary>What it adds</summary>
<ul>
<li><code>Namespace</code> and <code>NamespaceFld</code> — hierarchical error location by field name or tag</li>
<li><code>LocalizedError</code> interface and <code>AsDecodingErrors()</code></li>
<li>Error kinds, and a refactor of error handling across the codebase</li>
</ul>
<p>Nine commits. Still open when the project was archived in July 2024;
<a href="https://github.com/go-viper/mapstructure">go-viper/mapstructure</a> is the successor.</p>
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4><a href="https://github.com/lucaf/career-ai-agent">career-ai-agent</a> &nbsp;<sub>Python</sub></h4>
<p>A service that answers questions about a professional history, grounded in supplied
documents. Pluggable LLM providers, streaming responses, remote profile storage so
source material never enters the repository.</p>

</td>
<td width="50%" valign="top">

<h4><a href="https://github.com/lucaf/WTools/tree/v2.0">WTools v2.0</a> &nbsp;<sub>MATLAB</sub></h4>
<p>A toolbox for time-frequency analysis of infant EEG. I rewrote it between October
2023 and June 2024 — 116 commits merged as v2.0, fourteen merged pull requests since 2023.</p>
<details>
<summary>What the rewrite covered</summary>
<ul>
<li>The logging, project and utility core</li>
<li>Channel location and spline handling, with Cz restore for EGI layouts</li>
<li>Precise time-domain computation for Morlet wavelets, with FWHM reported so the
time–frequency tradeoff is stated rather than assumed</li>
<li>Baseline normalisation, dB plots, colorbar ranges</li>
<li>Export of CWT real and imaginary components; single-header TSV output</li>
</ul>
</details>
<p>Described in Ferrari A., <b>Filippin L.</b>, Buiatti M., Parise E. (2025),
<i>WTools: a MATLAB-based toolbox for time-frequency analysis of infant data.</i></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h4><a href="https://github.com/lucaf/heiry">heiry</a> &nbsp;<sub>Go</sub></h4>
<p>Single inheritance with overridable methods for Go. Ancestors are embedded by value and
implementations registered explicitly. Virtual calls reach the most-derived implementation,
parent calls the closest one below the caller's level, both as typed method calls.
heirygen can write the boilerplate.</p>

</td>
<td width="50%" valign="top">

<h4><a href="https://github.com/lucaf/depmag">DepMag</a> &nbsp;<sub>Go</sub> &nbsp;<img src="https://img.shields.io/badge/work_in_progress-9a6700?style=flat-square" alt="Work in progress" align="top"></h4>
<p>Dependency analysis for Go. It ranks direct
dependencies by the packages they own, shows what dropping one would actually remove
and what stays reachable through others, and finds which dependencies keep an indirect
module or package in the build.</p>

</td>
</tr>
</table>


### Activity

<p align="center">
  <img src="https://raw.githubusercontent.com/lucaf/lucaf/metrics/metrics.calendar.svg" alt="Contribution calendar" width="52%">
  <img src="https://raw.githubusercontent.com/lucaf/lucaf/metrics/contributions.svg" alt="Contribution breakdown" width="42%">
</p>
