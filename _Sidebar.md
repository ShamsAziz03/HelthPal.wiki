# Health Education 
The Localized Health Guides module provides simple, visual, easy-to-understand educational content in Arabic. These guides cover essential topics such as first aid, chronic illness management, maternal care, nutrition, and preventive health.

The system ensures reliable, culturally appropriate health information is accessible to NGOs, clinics, partners, and communities.
<html>
<body>
<!--StartFragment--><h2 data-start="486" data-end="512"><strong data-start="489" data-end="512">Health Guide Entity</strong></h2>
<p data-start="514" data-end="582">Represents an educational health resource in the HealthPal platform.</p>
<h3 data-start="584" data-end="602"><strong data-start="588" data-end="602">Attributes</strong></h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Field | Description
-- | --
guideId (PK) | Unique identifier for the guide.
title | Guide title (e.g., “Basic First Aid for Burns”).
category | Category such as first-aid, chronic-illness, maternal-care, nutrition, mental-health, etc.
content | Text/visual content (Markdown, text, structured JSON).
language | Language of the guide (e.g., ar for Arabic).
createdBy | Admin/NGO who created the guide.
tags | Optional keywords for search (e.g., “diabetes”, “CPR”).
createdAt | Creation timestamp.
updatedAt | Last update timestamp.

</div></div>
<hr data-start="1230" data-end="1233">
<h2 data-start="1235" data-end="1282"><strong data-start="1238" data-end="1282">Health Education Service (Model Methods)</strong></h2>
<p data-start="1284" data-end="1331">Handles database operations and business logic.</p>
<h3 data-start="1333" data-end="1353"><strong data-start="1337" data-end="1353">Core Methods</strong></h3>
<ul data-start="1355" data-end="1626">
<li data-start="1355" data-end="1371">
<p data-start="1357" data-end="1371"><code data-start="1357" data-end="1371">create(data)</code></p>
</li>
<li data-start="1372" data-end="1384">
<p data-start="1374" data-end="1384"><code data-start="1374" data-end="1384">getAll()</code></p>
</li>
<li data-start="1385" data-end="1400">
<p data-start="1387" data-end="1400"><code data-start="1387" data-end="1400">getById(id)</code></p>
</li>
<li data-start="1401" data-end="1428">
<p data-start="1403" data-end="1428"><code data-start="1403" data-end="1428">getByCategory(category)</code></p>
</li>
<li data-start="1429" data-end="1485">
<p data-start="1431" data-end="1485"><code data-start="1431" data-end="1448">getCategories()</code> — returns unique list of categories.</p>
</li>
<li data-start="1486" data-end="1512">
<p data-start="1488" data-end="1512"><code data-start="1488" data-end="1512">update(id, updateData)</code></p>
</li>
<li data-start="1513" data-end="1527">
<p data-start="1515" data-end="1527"><code data-start="1515" data-end="1527">delete(id)</code></p>
</li>
<li data-start="1528" data-end="1626">
<p data-start="1530" data-end="1549"><code data-start="1530" data-end="1547">getStatistics()</code></p>
<ul data-start="1552" data-end="1626">
<li data-start="1552" data-end="1578">
<p data-start="1554" data-end="1578">Total number of guides</p>
</li>
<li data-start="1581" data-end="1602">
<p data-start="1583" data-end="1602">Count by category</p>
</li>
<li data-start="1605" data-end="1626">
<p data-start="1607" data-end="1626">Count by language</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1628" data-end="1631">
<h2 data-start="1633" data-end="1667"><strong data-start="1636" data-end="1667">Health Education Controller</strong></h2>
<p data-start="1669" data-end="1685">Responsible for:</p>
<ul data-start="1687" data-end="1831">
<li data-start="1687" data-end="1707">
<p data-start="1689" data-end="1707">Validating input</p>
</li>
<li data-start="1708" data-end="1765">
<p data-start="1710" data-end="1765">Authorization (Admin-only for create, update, delete)</p>
</li>
<li data-start="1766" data-end="1790">
<p data-start="1768" data-end="1790">Formatting responses</p>
</li>
<li data-start="1791" data-end="1831">
<p data-start="1793" data-end="1831">Forwarding requests to service layer</p>
</li>
</ul>
<hr data-start="1833" data-end="1836">
<h1 data-start="1838" data-end="1874"><strong data-start="1840" data-end="1874">Health Education API Endpoints</strong></h1>
<h2 data-start="1876" data-end="1904"><strong data-start="1879" data-end="1904">Create a Health Guide</strong></h2>
<p data-start="1905" data-end="2024"><strong data-start="1905" data-end="1918">Endpoint:</strong> <code data-start="1919" data-end="1948">POST /api/health-education/</code><br data-start="1948" data-end="1951">
<strong data-start="1951" data-end="1961">Roles:</strong> Admin<br data-start="1967" data-end="1970">
<strong data-start="1970" data-end="1986">Description:</strong> Creates a new localized health guide.</p>
<hr data-start="2026" data-end="2029">
<h2 data-start="2031" data-end="2052"><strong data-start="2034" data-end="2052">Get All Guides</strong></h2>
<p data-start="2053" data-end="2163"><strong data-start="2053" data-end="2066">Endpoint:</strong> <code data-start="2067" data-end="2095">GET /api/health-education/</code><br data-start="2095" data-end="2098">
<strong data-start="2098" data-end="2108">Roles:</strong> Public<br data-start="2115" data-end="2118">
<strong data-start="2118" data-end="2134">Description:</strong> Retrieves all health guides.</p>
<hr data-start="2165" data-end="2168">
<h2 data-start="2170" data-end="2192"><strong data-start="2173" data-end="2192">Get Guide by ID</strong></h2>
<p data-start="2193" data-end="2316"><strong data-start="2193" data-end="2206">Endpoint:</strong> <code data-start="2207" data-end="2238">GET /api/health-education/:id</code><br data-start="2238" data-end="2241">
<strong data-start="2241" data-end="2251">Roles:</strong> Public<br data-start="2258" data-end="2261">
<strong data-start="2261" data-end="2277">Description:</strong> Returns a single guide’s full details.</p>
<hr data-start="2318" data-end="2321">
<h2 data-start="2323" data-end="2352"><strong data-start="2326" data-end="2352">Get Guides by Category</strong></h2>
<p data-start="2353" data-end="2498"><strong data-start="2353" data-end="2366">Endpoint:</strong> <code data-start="2367" data-end="2413">GET /api/health-education/category/:category</code><br data-start="2413" data-end="2416">
<strong data-start="2416" data-end="2426">Roles:</strong> Public<br data-start="2433" data-end="2436">
<strong data-start="2436" data-end="2452">Description:</strong> Returns all guides under a specific category.</p>
<hr data-start="2500" data-end="2503">
<h2 data-start="2505" data-end="2530"><strong data-start="2508" data-end="2530">Get All Categories</strong></h2>
<p data-start="2531" data-end="2676"><strong data-start="2531" data-end="2544">Endpoint:</strong> <code data-start="2545" data-end="2593">GET /api/health-education/meta/categories/list</code><br data-start="2593" data-end="2596">
<strong data-start="2596" data-end="2606">Roles:</strong> Public<br data-start="2613" data-end="2616">
<strong data-start="2616" data-end="2632">Description:</strong> Returns a list of all available categories.</p>
<hr data-start="2678" data-end="2681">
<h2 data-start="2683" data-end="2704"><strong data-start="2686" data-end="2704">Update a Guide</strong></h2>
<p data-start="2705" data-end="2858"><strong data-start="2705" data-end="2718">Endpoint:</strong> <code data-start="2719" data-end="2750">PUT /api/health-education/:id</code><br data-start="2750" data-end="2753">
<strong data-start="2753" data-end="2763">Roles:</strong> Admin<br data-start="2769" data-end="2772">
<strong data-start="2772" data-end="2788">Description:</strong> Updates guide fields such as title, content, category, language, etc.</p>
<hr data-start="2860" data-end="2863">
<h2 data-start="2865" data-end="2886"><strong data-start="2868" data-end="2886">Delete a Guide</strong></h2>
<p data-start="2887" data-end="3018"><strong data-start="2887" data-end="2900">Endpoint:</strong> <code data-start="2901" data-end="2935">DELETE /api/health-education/:id</code><br data-start="2935" data-end="2938">
<strong data-start="2938" data-end="2948">Roles:</strong> Admin<br data-start="2954" data-end="2957">
<strong data-start="2957" data-end="2973">Description:</strong> Permanently removes a guide from the system.</p>
<hr data-start="3020" data-end="3023">
<h2 data-start="3025" data-end="3046"><strong data-start="3028" data-end="3046">Get Statistics</strong></h2>
<p data-start="3047" data-end="3232"><strong data-start="3047" data-end="3060">Endpoint:</strong> <code data-start="3061" data-end="3104">GET /api/health-education/meta/statistics</code><br data-start="3104" data-end="3107">
<strong data-start="3107" data-end="3117">Roles:</strong> Admin<br data-start="3123" data-end="3126">
<strong data-start="3126" data-end="3142">Description:</strong> Provides aggregated statistics such as total guides, category counts, and languages used.</p><!--EndFragment-->
</body>
</html>
