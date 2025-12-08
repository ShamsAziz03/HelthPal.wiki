<html>
<body>
<!--StartFragment--><h1 data-start="237" data-end="267"><strong data-start="239" data-end="267">Public Health Alerts API</strong></h1>
<p data-start="269" data-end="503">The <strong data-start="273" data-end="297">Public Health Alerts</strong> module provides real-time notifications on urgent public health issues. Alerts cover disease outbreaks, air quality warnings, unsafe water conditions, environmental hazards, and critical medical shortages.</p>
<p data-start="505" data-end="663">This system ensures communities, clinics, NGOs, and partners receive timely, verified, and actionable information needed for public safety and rapid response.</p>
<hr data-start="665" data-end="668">
<h2 data-start="670" data-end="703"><strong data-start="673" data-end="703">Public Health Alert Entity</strong></h2>
<p data-start="705" data-end="795">Represents a real-time health or environmental alert stored within the HealthPal platform.</p>
<h3 data-start="797" data-end="815"><strong data-start="801" data-end="815">Attributes</strong></h3>

Field | Description  
-- | --  
alertId (PK) | Unique identifier for the alert.  
title | Alert title (e.g., “Air Quality Hazard – PM2.5 High”).  
description | Detailed explanation of the issue.  
severity | Severity level (low, moderate, high, critical).  
area | Geographic area affected (city, region, governorate).  
status | active, expired, or resolved.  
type | Type of alert (outbreak, air-quality, environmental, medical-shortage, etc.).  
issuedAt | Timestamp when the alert was issued.  
expiresAt | Optional expiration time.  
metadata | Any extra structured data (AQI levels, disease type, etc.). 

</div>
<hr data-start="1521" data-end="1524">
<h2 data-start="1526" data-end="1562"><strong data-start="1529" data-end="1562">Alert Service (Model Methods)</strong></h2>
<p data-start="1564" data-end="1651">Handles all data operations such as creating, filtering, updating, and expiring alerts.</p>
<h3 data-start="1653" data-end="1673"><strong data-start="1657" data-end="1673">Core Methods</strong></h3>
<ul data-start="1675" data-end="2021">
<li data-start="1675" data-end="1696">
<p data-start="1677" data-end="1696"><code data-start="1677" data-end="1696">createAlert(data)</code></p>
</li>
<li data-start="1697" data-end="1715">
<p data-start="1699" data-end="1715"><code data-start="1699" data-end="1715">getAllAlerts()</code></p>
</li>
<li data-start="1716" data-end="1737">
<p data-start="1718" data-end="1737"><code data-start="1718" data-end="1737">getActiveAlerts()</code></p>
</li>
<li data-start="1738" data-end="1759">
<p data-start="1740" data-end="1759"><code data-start="1740" data-end="1759">getRecentAlerts()</code></p>
</li>
<li data-start="1760" data-end="1854">
<p data-start="1762" data-end="1786"><code data-start="1762" data-end="1784">getAlertStatistics()</code></p>
<ul data-start="1789" data-end="1854">
<li data-start="1789" data-end="1805">
<p data-start="1791" data-end="1805">Total alerts</p>
</li>
<li data-start="1808" data-end="1829">
<p data-start="1810" data-end="1829">Active vs expired</p>
</li>
<li data-start="1832" data-end="1854">
<p data-start="1834" data-end="1854">Counts by severity</p>
</li>
</ul>
</li>
<li data-start="1855" data-end="1880">
<p data-start="1857" data-end="1880"><code data-start="1857" data-end="1880">getAlertById(alertId)</code></p>
</li>
<li data-start="1881" data-end="1914">
<p data-start="1883" data-end="1914"><code data-start="1883" data-end="1914">getAlertsBySeverity(severity)</code></p>
</li>
<li data-start="1915" data-end="1940">
<p data-start="1917" data-end="1940"><code data-start="1917" data-end="1940">getAlertsByArea(area)</code></p>
</li>
<li data-start="1941" data-end="1971">
<p data-start="1943" data-end="1971"><code data-start="1943" data-end="1971">updateAlert(alertId, data)</code></p>
</li>
<li data-start="1972" data-end="1996">
<p data-start="1974" data-end="1996"><code data-start="1974" data-end="1996">expireAlert(alertId)</code></p>
</li>
<li data-start="1997" data-end="2021">
<p data-start="1999" data-end="2021"><code data-start="1999" data-end="2021">deleteAlert(alertId)</code></p>
</li>
</ul>
<hr data-start="2023" data-end="2026">
<h2 data-start="2028" data-end="2051"><strong data-start="2031" data-end="2051">Alert Controller</strong></h2>
<p data-start="2053" data-end="2069">Responsible for:</p>
<ul data-start="2071" data-end="2222">
<li data-start="2071" data-end="2091">
<p data-start="2073" data-end="2091">Input validation</p>
</li>
<li data-start="2092" data-end="2154">
<p data-start="2094" data-end="2154">Authorization checks (Admin-only for create/update/delete)</p>
</li>
<li data-start="2155" data-end="2179">
<p data-start="2157" data-end="2179">Formatting responses</p>
</li>
<li data-start="2180" data-end="2222">
<p data-start="2182" data-end="2222">Mapping HTTP requests to service logic</p>
</li>
</ul>
<hr data-start="2224" data-end="2227">
<h1 data-start="2229" data-end="2265"><strong data-start="2231" data-end="2265">Public Health Alerts Endpoints</strong></h1>
<h2 data-start="2267" data-end="2286"><strong data-start="2270" data-end="2286">Create Alert</strong></h2>
<p data-start="2287" data-end="2453"><strong data-start="2287" data-end="2300">Endpoint:</strong> <code data-start="2301" data-end="2334">POST /api/alerts/</code><br data-start="2334" data-end="2337">
<strong data-start="2337" data-end="2347">Roles:</strong> Admin<br data-start="2353" data-end="2356">
<strong data-start="2356" data-end="2372">Description:</strong> Creates a new public health alert. Used for immediate warnings or notifications.</p>
<hr data-start="2455" data-end="2458">
<h2 data-start="2460" data-end="2481"><strong data-start="2463" data-end="2481">Get All Alerts</strong></h2>
<p data-start="2482" data-end="2616"><strong data-start="2482" data-end="2495">Endpoint:</strong> <code data-start="2496" data-end="2528">GET /api/alerts/</code><br data-start="2528" data-end="2531">
<strong data-start="2531" data-end="2541">Roles:</strong> Public<br data-start="2548" data-end="2551">
<strong data-start="2551" data-end="2567">Description:</strong> Returns every alert (active, expired, resolved).</p>
<hr data-start="2618" data-end="2621">
<h2 data-start="2623" data-end="2647"><strong data-start="2626" data-end="2647">Get Active Alerts</strong></h2>
<p data-start="2648" data-end="2789"><strong data-start="2648" data-end="2661">Endpoint:</strong> <code data-start="2662" data-end="2700">GET /api/alerts/active</code><br data-start="2700" data-end="2703">
<strong data-start="2703" data-end="2713">Roles:</strong> Public<br data-start="2720" data-end="2723">
<strong data-start="2723" data-end="2739">Description:</strong> Returns all alerts currently active and relevant.</p>
<hr data-start="2791" data-end="2794">
<h2 data-start="2796" data-end="2820"><strong data-start="2799" data-end="2820">Get Recent Alerts</strong></h2>
<p data-start="2821" data-end="2969"><strong data-start="2821" data-end="2834">Endpoint:</strong> <code data-start="2835" data-end="2873">GET /api/alerts/recent</code><br data-start="2873" data-end="2876">
<strong data-start="2876" data-end="2886">Roles:</strong> Public<br data-start="2893" data-end="2896">
<strong data-start="2896" data-end="2912">Description:</strong> Returns the most recent alerts (based on issuance time).</p>
<hr data-start="2971" data-end="2974">
<h2 data-start="2976" data-end="3004"><strong data-start="2979" data-end="3004">Get Alerts Statistics</strong></h2>
<p data-start="3005" data-end="3182"><strong data-start="3005" data-end="3018">Endpoint:</strong> <code data-start="3019" data-end="3057">GET /api/alerts/status</code><br data-start="3057" data-end="3060">
<strong data-start="3060" data-end="3070">Roles:</strong> Public, Admin<br data-start="3084" data-end="3087">
<strong data-start="3087" data-end="3103">Description:</strong> Returns aggregated statistics such as active counts and severity distribution.</p>
<hr data-start="3184" data-end="3187">
<h2 data-start="3189" data-end="3218"><strong data-start="3192" data-end="3218">Get Alerts by Severity</strong></h2>
<p data-start="3219" data-end="3383"><strong data-start="3219" data-end="3232">Endpoint:</strong> <code data-start="3233" data-end="3283">GET /api/alerts/severity/:severity</code><br data-start="3283" data-end="3286">
<strong data-start="3286" data-end="3296">Roles:</strong> Public<br data-start="3303" data-end="3306">
<strong data-start="3306" data-end="3322">Description:</strong> Filters alerts based on severity (e.g., critical, moderate).</p>
<hr data-start="3385" data-end="3388">
<h2 data-start="3390" data-end="3415"><strong data-start="3393" data-end="3415">Get Alerts by Area</strong></h2>
<p data-start="3416" data-end="3567"><strong data-start="3416" data-end="3429">Endpoint:</strong> <code data-start="3430" data-end="3472">GET /api/alerts/area/:area</code><br data-start="3472" data-end="3475">
<strong data-start="3475" data-end="3485">Roles:</strong> Public<br data-start="3492" data-end="3495">
<strong data-start="3495" data-end="3511">Description:</strong> Returns alerts affecting a specific location or region.</p>
<hr data-start="3569" data-end="3572">
<h2 data-start="3574" data-end="3596"><strong data-start="3577" data-end="3596">Get Alert by ID</strong></h2>
<p data-start="3597" data-end="3729"><strong data-start="3597" data-end="3610">Endpoint:</strong> <code data-start="3611" data-end="3651">GET /api/alerts/:alertId</code><br data-start="3651" data-end="3654">
<strong data-start="3654" data-end="3664">Roles:</strong> Public<br data-start="3671" data-end="3674">
<strong data-start="3674" data-end="3690">Description:</strong> Retrieves details of a specific alert.</p>
<hr data-start="3731" data-end="3734">
<h2 data-start="3736" data-end="3755"><strong data-start="3739" data-end="3755">Update Alert</strong></h2>
<p data-start="3756" data-end="3936"><strong data-start="3756" data-end="3769">Endpoint:</strong> <code data-start="3770" data-end="3810">PUT /api/alerts/:alertId</code><br data-start="3810" data-end="3813">
<strong data-start="3813" data-end="3823">Roles:</strong> Admin<br data-start="3829" data-end="3832">
<strong data-start="3832" data-end="3848">Description:</strong> Updates any editable alert field: severity, area, description, expiration, status, etc.</p>
<hr data-start="3938" data-end="3941">
<h2 data-start="3943" data-end="3962"><strong data-start="3946" data-end="3962">Expire Alert</strong></h2>
<p data-start="3963" data-end="4103"><strong data-start="3963" data-end="3976">Endpoint:</strong> <code data-start="3977" data-end="4026">PATCH /api/alerts/:alertId/expire</code><br data-start="4026" data-end="4029">
<strong data-start="4029" data-end="4039">Roles:</strong> Admin<br data-start="4045" data-end="4048">
<strong data-start="4048" data-end="4064">Description:</strong> Marks an alert as expired immediately.</p>
<hr data-start="4105" data-end="4108">
<h2 data-start="4110" data-end="4129"><strong data-start="4113" data-end="4129">Delete Alert</strong></h2>
<p data-start="4130" data-end="4272"><strong data-start="4130" data-end="4143">Endpoint:</strong> <code data-start="4144" data-end="4187">DELETE /api/alerts/:alertId</code><br data-start="4187" data-end="4190">
<strong data-start="4190" data-end="4200">Roles:</strong> Admin<br data-start="4206" data-end="4209">
<strong data-start="4209" data-end="4225">Description:</strong> Permanently removes the alert from the system.</p><!--EndFragment-->
</body>
</html>