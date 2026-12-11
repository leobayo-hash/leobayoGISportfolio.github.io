<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Leonard Olubayo-Adamu | GIS Analyst Portfolio</title>
<style>
  :root{
    --primary:#0f4c5c; --accent:#e36414; --light:#f5f7f8; --dark:#1a2b33;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{font-family:'Segoe UI',Arial,sans-serif;color:var(--dark);background:var(--light);line-height:1.6;}
  /* NAV */
  nav{position:fixed;top:0;width:100%;background:rgba(15,76,92,.95);z-index:100;display:flex;justify-content:space-between;align-items:center;padding:.8rem 5%;flex-wrap:wrap;}
  nav .logo{color:#fff;font-weight:700;font-size:1.1rem;}
  nav .logo span{color:var(--accent);}
  nav a{color:#fff;text-decoration:none;margin-left:1.4rem;font-size:.95rem;}
  nav a:hover{color:var(--accent);}
  /* HERO */
  header{background:linear-gradient(135deg,var(--primary) 0%,#17657b 100%);color:#fff;padding:9rem 5% 5rem;display:flex;align-items:center;gap:3rem;flex-wrap:wrap;}
  header img{width:190px;height:190px;border-radius:50%;object-fit:cover;border:5px solid rgba(255,255,255,.35);box-shadow:0 8px 25px rgba(0,0,0,.35);}
  header h1{font-size:2.6rem;margin-bottom:.4rem;}
  header h2{font-size:1.25rem;font-weight:400;color:#ffd9bd;margin-bottom:1rem;}
  header p{max-width:640px;color:#dcebee;}
  .contact-row{margin-top:1.2rem;display:flex;gap:1.5rem;flex-wrap:wrap;font-size:.95rem;}
  .contact-row a{color:#fff;text-decoration:none;border-bottom:1px dotted #7fb3c0;}
  .contact-row a:hover{color:var(--accent);}
  section{padding:4rem 5%;}
  section h2.title{font-size:2rem;color:var(--primary);margin-bottom:1.6rem;position:relative;padding-bottom:.5rem;}
  section h2.title::after{content:"";position:absolute;left:0;bottom:0;width:60px;height:4px;background:var(--accent);}
  /* SKILLS */
  .skills{display:flex;flex-wrap:wrap;gap:.7rem;}
  .skill{background:#fff;border:1px solid #d7e2e5;border-left:4px solid var(--accent);padding:.55rem 1rem;border-radius:6px;font-size:.92rem;box-shadow:0 2px 6px rgba(0,0,0,.05);}
  /* PROJECTS */
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(330px,1fr));gap:1.8rem;}
  .card{background:#fff;border-radius:10px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,.08);display:flex;flex-direction:column;transition:transform .2s;}
  .card:hover{transform:translateY(-5px);}
  .card .thumb{height:230px;overflow:hidden;background:#eee;display:flex;align-items:center;justify-content:center;}
  .card .thumb img{width:100%;height:100%;object-fit:cover;object-position:top;transition:transform .35s;}
  .card:hover .thumb img{transform:scale(1.05);}
  .card .body{padding:1.2rem 1.3rem 1.4rem;}
  .card .tags{margin-bottom:.6rem;}
  .tag{display:inline-block;background:#e8f1f3;color:var(--primary);font-size:.72rem;font-weight:600;padding:.2rem .6rem;border-radius:12px;margin:0 .3rem .3rem 0;letter-spacing:.3px;}
  .card h3{font-size:1.08rem;margin-bottom:.5rem;color:var(--dark);}
  .card p{font-size:.9rem;color:#4a5a61;}
  .gallery{display:grid;grid-template-columns:repeat(auto-fill,minmax(160px,1fr));gap:.5rem;margin-top:.8rem;}
  .gallery img{width:100%;height:120px;object-fit:cover;object-position:top;border-radius:6px;cursor:pointer;transition:transform .2s;}
  .gallery img:hover{transform:scale(1.04);}
  /* Lightbox */
  #lightbox{display:none;position:fixed;inset:0;background:rgba(0,0,0,.9);z-index:200;align-items:center;justify-content:center;flex-direction:column;padding:2rem;}
  #lightbox img{max-width:92%;max-height:88vh;border-radius:6px;box-shadow:0 0 40px rgba(0,0,0,.6);}
  #lightbox .cap{color:#fff;margin-top:1rem;font-size:1rem;}
  #lightbox .close{position:absolute;top:1.2rem;right:1.6rem;color:#fff;font-size:2.2rem;cursor:pointer;}
  /* CONTACT */
  #contact{background:var(--dark);color:#e6eef0;}
  #contact .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(230px,1fr));gap:1.2rem;margin-top:1rem;}
  #contact .c{background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.12);border-radius:8px;padding:1.3rem;}
  #contact .c h4{color:var(--accent);font-size:.85rem;text-transform:uppercase;letter-spacing:1px;margin-bottom:.4rem;}
  #contact .c a{color:#fff;text-decoration:none;}
  footer{background:#122027;color:#8fa6ac;text-align:center;padding:1.2rem;font-size:.85rem;}
  @media(max-width:640px){header{padding-top:7rem;}header h1{font-size:1.9rem;}}
</style>
<base target="_blank">
</head>
<body>

<nav>
  <div class="logo">Leonard <span>Olubayo-Adamu</span></div>
  <div>
    <a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#contact">Contact</a>
  </div>
</nav>

<header id="about">
  <img src="C:\Users\User\Downloads\Profile Pic.JPG" alt="Leonard Olubayo-Adamu">
  <div>
    <h1>Leonard Olubayo-Adamu</h1>
    <h2>GIS Analyst &amp; Geospatial Specialist</h2>
    <p>Results-driven GIS professional based in Brandon, Manitoba, with hands-on experience across the full geospatial workflow — spatial analysis, suitability modelling, cartographic design, field GPS data collection, and crime hotspot analysis. I transform spatial data into clear, decision-ready maps and insights for municipal planning, environmental management, and public safety.</p>
    <div class="contact-row">
      <span>📍 201 Maryland Avenue, Brandon, MB R7A 6X8</span>
      <span>📞 <a href="tel:14315420316">431-542-0316</a></span>
      <span>✉️ <a href="mailto:leobayo24@gmail.com">leobayo24@gmail.com</a></span>
    </div>
  </div>
</header>

<!-- ================= SKILLS ================= -->
<section class="skills" id="skills">
  <div class="inner">
    <span class="kicker">Capabilities</span>
    <h2 class="sec-title">Skills &amp; Tools</h2>
    <p class="sec-sub">A practical toolkit covering desktop GIS, scripting, remote sensing, and web delivery.</p>
    <div class="skill-groups">
      <div class="skill-card">
        <h3>GIS Software</h3>
        <span class="tag">ArcGIS Pro</span><span class="tag">QGIS</span><span class="tag">ERDAS Imagine</span>
        <span class="tag">Global Mapper</span><span class="tag">Google Earth Engine</span>
      </div>
      <div class="skill-card">
        <h3>Programming &amp; Automation</h3>
        <span class="tag">Python (ArcPy, GeoPandas, Rasterio)</span><span class="tag">SQL / PostGIS</span>
        <span class="tag">R</span><span class="tag">Jupyter</span><span class="tag">ModelBuilder</span>
      </div>
      <div class="skill-card">
        <h3>Analysis Methods</h3>
        <span class="tag">Supervised classification</span><span class="tag">NDVI / change detection</span>
        <span class="tag">Kernel density &amp; Gi*</span><span class="tag">Least-cost path / MCA</span>
        <span class="tag">Watershed &amp; hydrology</span><span class="tag">Network analysis</span>
      </div>
      <div class="skill-card">
        <h3>Data &amp; Delivery</h3>
        <span class="tag">PostGIS / PostgreSQL</span><span class="tag">GeoServer</span>
        <span class="tag">Leaflet / web maps</span><span class="tag">LiDAR</span>
        <span class="tag">Drone imagery</span><span class="tag">ArcGIS StoryMaps</span>
      </div>
    </div>
  </div>
</section>

<section id="projects">
  <h2 class="title">Selected Projects</h2>
  <div class="grid">

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Downloads\Vancouver HotSpot Analysis.jpg" alt="Vancouver crime hotspot analysis"></div>
      <div class="body">
        <div class="tags"><span class="tag">Spatial Statistics</span><span class="tag">Crime Mapping</span><span class="tag">ArcGIS Pro</span></div>
        <h3>Vancouver Theft-from-Vehicle Hotspot Analysis</h3>
        <p>Applied Getis-Ord Gi* hotspot statistics to 2020 Vancouver Police Department crime data to identify statistically significant clusters of theft from vehicles across city neighbourhoods. Results reveal pronounced hotspots concentrated in the downtown core, supporting targeted patrol deployment and crime-prevention planning.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\Redlands Suitability Analysis.png" alt="Redlands housing suitability"></div>
      <div class="body">
        <div class="tags"><span class="tag">Suitability Analysis</span><span class="tag">Housing</span><span class="tag">Multi-criteria</span></div>
        <h3>Suitable Three-Bedroom Housing — City of Redlands, CA</h3>
        <p>Multi-criteria suitability analysis identifying parcels in Redlands suited to three-bedroom residential development. Criteria combined parcel zoning, proximity to schools, parks, and road networks to produce a ranked suitability surface and recommended candidate sites.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Downloads\Site Suitability Analysis for Save or Sprague's Pipita.png" alt="Sprague's Pipit habitat suitability"></div>
      <div class="body">
        <div class="tags"><span class="tag">Environmental GIS</span><span class="tag">Conservation</span><span class="tag">Habitat Modelling</span></div>
        <h3>Habitat Suitability — Save Our Sprague's Pipits (SOSP)</h3>
        <p>Site suitability analysis supporting conservation of the endangered Sprague's Pipit. Land-cover, soil, and grassland condition layers were weighted and combined to map priority breeding areas and candidate stewardship parcels across the study region.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\Swan Valley West Erosion Potential Index.png" alt="Swan Valley erosion potential index"></div>
      <div class="body">
        <div class="tags"><span class="tag">Raster Analysis</span><span class="tag">Terrain</span><span class="tag">Environmental Risk</span></div>
        <h3>Swan Valley West Erosion Potential Index</h3>
        <p>Derived an erosion potential index for the Swan Valley West study area by combining terrain and land-cover inputs into a classified raster surface, quantifying erosion risk classes (0–375) to inform land-use and watershed management decisions.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\City of Brandon Maintenance District.png" alt="Brandon maintenance districts"></div>
      <div class="body">
        <div class="tags"><span class="tag">Cartography</span><span class="tag">Map Series</span><span class="tag">Municipal GIS</span></div>
        <h3>City of Brandon Maintenance District Atlas</h3>
        <p>Produced a multi-page atlas of the City of Brandon's 22 maintenance districts, each page featuring district boundaries, parks, building footprints, and ownership parcels with standardized legends, scale bars, north arrows, and locator inset maps.</p>
        <div class="gallery">
          <img src="C:\Users\User\Desktop\Portfolio docu\City of Brandon Maintenance District 2.png" alt="District 2">
          <img src="C:\Users\User\Desktop\Portfolio docu\City of Brandon Maintenance District 3.png" alt="District 3">
          <img src="C:\Users\User\Desktop\Portfolio docu\City of Brandon Maintenance District 10.png" alt="District 10">
          <img src="C:\Users\User\Desktop\Portfolio docu\City of Brandon Maintenance District 22.png" alt="District 22">
        </div>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\GPS Field Sampling in City of Brandon.png" alt="GPS field sampling Brandon"></div>
      <div class="body">
        <div class="tags"><span class="tag">GPS</span><span class="tag">GPX</span><span class="tag">Field Data</span></div>
        <h3>GPS Field Sampling — City of Brandon</h3>
        <p>Collected and processed field GPS tracks and waypoints around Brandon water bodies, distinguishing sensitive areas, open water, sampling sites, and sampling areas. Delivered as an annotated orthophoto base map with a full attribute table for 30+ sample points.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\New Westman Adult Living Community.png" alt="New Westman adult living community"></div>
      <div class="body">
        <div class="tags"><span class="tag">Network Analysis</span><span class="tag">Census Data</span><span class="tag">Location Planning</span></div>
        <h3>Centrally Located Adult Living Community — Western Manitoba</h3>
        <p>Combined 2011/2016 Statistics Canada census populations with accessibility (median) analysis to identify the most central and most accessible town in western Manitoba for a new adult living community — demonstrating location-allocation reasoning for service planning.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\North and South Cypress Soil type Classificaion.png" alt="Cypress soil classification"></div>
      <div class="body">
        <div class="tags"><span class="tag">Soil Mapping</span><span class="tag">Data Classification</span><span class="tag">Agriculture</span></div>
        <h3>North &amp; South Cypress Soil Type Classification</h3>
        <p>Classified and symbolized detailed soil landscape units across the North and South Cypress region of Manitoba, producing a publication-quality soil-type reference map at 1:300,000 sourced from the Manitoba Land Initiative web repository.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\Urban Flooding in Capital Hill.png" alt="Urban flooding Capital Hill"></div>
      <div class="body">
        <div class="tags"><span class="tag">Base Mapping</span><span class="tag">Infrastructure</span><span class="tag">Hazard Mapping</span></div>
        <h3>Urban Flooding in Capital Hill</h3>
        <p>Baseline infrastructure map of the Capital Hill study area plotting recorded urban flooding locations against local and major road networks and rivers, providing a foundation for flood-risk screening and drainage planning.</p>
      </div>
    </div>

    <div class="card">
      <div class="thumb"><img src="C:\Users\User\Desktop\Portfolio docu\Street Map Labelling.png" alt="Labelled street map"></div>
      <div class="body">
        <div class="tags"><span class="tag">Cartography</span><span class="tag">Labelling</span><span class="tag">Map Design</span></div>
        <h3>Dynamic Street &amp; POI Labelling</h3>
        <p>Designed a dense urban reference map with advanced label placement and conflict resolution — streets, landmarks, and water features labelled for legibility at 1:15,000, showcasing production-ready cartographic finishing skills.</p>
      </div>
    </div>

  </div>
</section>

<section id="contact">
  <h2 class="title" style="color:#fff;">Get In Touch</h2>
  <p style="max-width:620px;margin-bottom:1rem;">Available for GIS analyst, geospatial technician, and cartography opportunities. Feel free to reach out.</p>
  <div class="cards">
    <div class="c"><h4>Address</h4>201 Maryland Avenue<br>Brandon, MB, Canada<br>R7A 6X8</div>
    <div class="c"><h4>Phone</h4><a href="tel:14315420316">431-542-0316</a></div>
    <div class="c"><h4>Email</h4><a href="mailto:leobayo24@gmail.com">leobayo24@gmail.com</a></div>
  </div>
</section>

<footer>© 2026 Leonard Olubayo-Adamu — GIS Analyst Portfolio</footer>

<div id="lightbox" onclick="this.style.display='none'">
  <span class="close">&times;</span>
  <img id="lb-img" src="" alt="">
  <div class="cap" id="lb-cap"></div>
</div>

<script>
document.querySelectorAll('.gallery img, .card .thumb img').forEach(img=>{
  img.style.cursor='zoom-in';
  img.addEventListener('click',()=>{
    document.getElementById('lb-img').src=img.src;
    document.getElementById('lb-cap').textContent=img.alt;
    document.getElementById('lightbox').style.display='flex';
  });
});
</script>
</body>
</html>
