---
layout: page
title: "Park accessibility in Champaign-Urbana"
description: "Mapping gaps in a ten-minute walking catchment and proposing pocket parks."
img: assets/img/matt-image10.jpg
importance: 1
category: planning
---

<link rel="stylesheet" href="{{ '/assets/css/portfolio-modern.css' | relative_url }}">

<div class="portfolio-modern">
  <h1>Park Walkability in Champaign-Urbana</h1>
  <p>A GIS analysis to determine how accessible Champaign-Urbana parks are for local youth and identify potential new park locations.</p>
  <p>Matt Raab - Master of Urban Planning Candidate</p>
  <p>February 1, 2025</p>
  <div class="story-chapters park-story">
    <section class="story-chapter" id="section-1">
      <div>
        <h2>Introduction</h2>
        <p>The Champaign and Urbana Park Districts have a long history of providing the community with quality parks for over a century.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-2">
      <div>
        <p>These spaces are where some of the community’s flagship events including Taste of Champaign-Urbana occur every year.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-3">
      <div>
        <p>With a vibrant community arts scene, these spaces are often used to support local musicians and artists; this provides the community with a point of pride and a shared sense of identity.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-4">
      <div>
        <p>At their essence, these spaces bring together community members for occasions that create lifelong memories.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-5">
      <div>
        <h2>Background</h2>
        <p>Over the past few decades, we have increasingly discovered how planners can design the built environment to positively impact human health at the community level. A key method of improving the health outcomes of a community is to design neighborhoods to be walkable so that people can increase their physical activity levels through walking, biking, and other methods of travel collectively known as active transportation. This topic is important to researchers as connections between public health and urban planning are increasingly being reconnected after decades of formalizing the fields as being separate from one another (Duhl &amp; Sanchez, 1999). The desire for walkable communities is also increasing among multiple generations of Americans, further justifying plans that realize this desire.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-6">
      <div>
        <p>Creating more walkable communities is also of interest to policymakers as research has shown that walkable urban areas make up only 1.2% of America’s 35 largest metropolitan areas but create 20% of the country's GDP.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-7">
      <div>
        <h2>Why A GIS Analysis?</h2>
        <p>Geographical Information Systems (GIS) are invaluable for identifying areas that are excelling in creating walkable spaces that promote park access for communities. It is also equally good at identifying which ones need more resources to create the walkable environments that less privileged communities deserve. It can be relatively easy to identify areas that are not as walkable compared to others simply by visually inspecting communities at the street level and by speaking with community members. GIS offers a means of creating a much more objective analysis of park accessibility in terms of walkability by allowing users to create maps that show walkability using well-sourced data. This allows for better decision-making and more precise allocation of resources to improve conditions of park accessibility.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-8">
      <div>
        <h2>Research Aims</h2>
        <ol><li>Identify which parks that lie within the census tracts of the twin cities of Champaign, Illinois and Urbana, Illinois have the greatest number of children</li><li>Identify the best route to get to the nearest park among the census tracts with the greatest number of children.</li></ol><p>The GIS technique used to find the answer to the first question is service area analysis and the technique to find the answer to the second question is closest facility analysis. These two analyses are both types of network analysis. Network analyses have many applications such as finding the most efficient route based on time or distance. Another use is to identify the closest facility of interest out of many options, such as the nearest park or grocery store.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-9">
      <div>
        <h2>Methods Summary</h2>
        <p>Files for the location of parks and the layout of streets were obtained from the Champaign County GIS Consortium’s data package available on the UIUC Webstore. Maps were also created to show the zoning of the proposed park locations on the Champaign County GIS Consortium’s interactive map because shapefiles for zoning were not available.</p>
      </div>
      <figure class="story-visual">
        <img src="{{ '/assets/original/story map/ccgisc_logo.png' | relative_url | replace: ' ', '%20' }}" alt="Champaign County GIS Consortium logo" loading="lazy">
      </figure>
    </section>
    <section class="story-chapter" id="section-10">
      <div>
        <p>The coordinates for the population mean center of each census tract were obtained from the United States Census Bureau’s website.</p>
      </div>
      <figure class="story-visual">
        <img src="{{ '/assets/original/story map/U.S._Census_Bureau_logo_post-2011.svg.png' | relative_url | replace: ' ', '%20' }}" alt="United States Census Bureau logo" loading="lazy">
      </figure>
    </section>
    <section class="story-chapter" id="section-11">
      <div>
        <p>Finally, data for displaying how many children live in each census tract was downloaded from the Centers for Disease Control and Prevention as part of their Social Vulnerability Index (SVI) database.</p>
      </div>
      <figure class="story-visual">
        <img src="{{ '/assets/original/story map/CDC_logo_2024.svg.png' | relative_url | replace: ' ', '%20' }}" alt="Centers for Disease Control and Prevention logo" loading="lazy">
      </figure>
    </section>
    <section class="story-chapter" id="section-12">
      <div>
        <h2>Park Types</h2>
        <p>Parks included in the analysis were either neighborhood or community parks. Other park types were present in the park shapefile including greenways and special-use parks. While greenways can act as parks, they more commonly function as transportation routes due to the paved segments that allow people to pass through them easily when traveling to another destination. For this reason, this park type was not included.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-13">
      <div>
        <h2>Park Types Continued</h2>
        <p>Special-use parks such as dog parks were not included in the analysis because not all members of the public are equally likely to use this type of park.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-14">
      <div>
        <p>Service area analysis was used to determine the area for which a less than ten-minute walk was possible to reach each park. Using a ten-minute walk as the standard for park accessibility was chosen due to national support for this metric garnered by the 10-Minute Walk campaign, which has over 300 cities committed to making parks accessible to all citizens within a ten minute walk from their home.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-15">
      <div>
        <h2>Results</h2>
        <p>The parks that lay within the census tracts that had the greatest number of children were predominantly in northern and western Champaign along with eastern Urbana. Upon visually inspecting the map, one can see that some population mean centers fall within the 10- minute walk coverage of multiple parks while others only have one. Still, other population mean centers do not fall within the service area of any park. The routes in red are where infrastructure improvements to improve walkability would be justified to improve children’s safety. These improvements could look like putting in more sidewalks, increasing pedestrian crossing time at intersections, and putting new pedestrian crossings in mid-block where pedestrians may already cross albeit unsafely</p>
      </div>
    </section>
    <section class="story-chapter" id="section-16">
      <div>
        <h2>New Park Criteria</h2>
        <p>There was also some opportunity to site new park locations to increase the park service area in Champaign. The criteria I used for identifying new park locations were as follows:</p>
      </div>
    </section>
    <section class="story-chapter" id="section-17">
      <div>
        <h2>The land must already be vacant with no free-standing structures</h2>
        <p>To not displace people’s homes or their businesses.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-18">
      <div>
        <h2>The land must already be zoned for single-family or multifamily housing</h2>
        <p>To place a new park as close as possible to where people already live</p>
      </div>
    </section>
    <section class="story-chapter" id="section-19">
      <div>
        <h2>The land must not be farmland</h2>
        <p>To limit growth sprawl and keep agricultural land in production with respect to the increasing value of land for food and bio-energy needs</p>
      </div>
    </section>
    <section class="story-chapter" id="section-20">
      <div>
        <h2>Proposed Park Location #1</h2>
        <p>The first park was sited in northern Champaign on McKinley Avenue on a plot of single-family-zoned land that borders commercial zoning.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-21">
      <div>
        <p>At this first proposed park location is a population mean center that is close by but is largely cut off from this park by train tracks. To increase accessibility, a pedestrian train crossing could be implemented. A vacant plot of land does exist on the other side of the tracks but is zoned for light industrial use.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-22">
      <div>
        <h2>Proposed Park Location #2</h2>
        <p>The second park is in west-central Champaign on a plot of privately owned land zoned for single-family housing.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-23">
      <div>
        <p>The nearest population mean center falls just outside of the nearest service area so this additional park location would likely result in coverage for this population mean center. Another benefit of this location is that is on a U-shaped street so car traffic would likely be reduced to only those that live on the street directly across the street from the park. The proposed location is also surrounded by single-family-zoned housing</p>
      </div>
    </section>
    <section class="story-chapter" id="section-24">
      <div>
        <h2>Limitations</h2>
        <p>A few difficulties presented themselves when finding new park locations. Areas that appeared to be vacant turned out to be subdivision retention ponds on closer inspection.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-25">
      <div>
        <p>Other areas in need of park coverage did have suitable land that was already used for other park types such as country clubs or dog parks.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-26">
      <div>
        <p>Another scenario occurred where a high density of mobile homes and trailer homes lacked park coverage but would have required expanding the Urbana municipal boundary to accommodate this.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-27">
      <div>
        <h2>Remarks</h2>
        <p>The results of the analysis benefit planners by showing what streets are justified in making improvements that promote walkability and safety. The service area analysis can benefit planners to see where the community’s needs are being adequately met in terms of park access and where there is a lack of equity. The proposed park locations can also act as starting points for having conversations about what the future of Champaign’s parks can look like.</p>
      </div>
    </section>
    <section class="story-chapter" id="section-28">
      <div>
        <h2>Credits</h2>
        <p>Professor Fang Fang, PhD and Shiva Sheikfarshi (PhD Candidate &amp; TA) for the guidance and encouragement on this project idea and for inspiring me to create this written report and adapt it into an ArcGIS Storymap.</p>
      </div>
    </section>
  </div>
  <p><a href="{{ '/projects/' | relative_url }}">All projects</a></p>
</div>
