<h1>Week 8</h1>
<p>(6/26/2019) - (7/3/2019)</p>
<h3>Goals for Week?<h3>
<p>Goal 1 - Create substantial changes to Attack Map.</p>
<p>Goal 2 - Gain exposure to Nifi and AWS Cloudwatch.</p>
<p>Goal 3 - Start studying AWS Practitioner material in preparation for certification.</p>
<h3>What have I done?</h3>
<p>1 - Implemented a Choropleth to local machine Attack Map to make more evident areas being attacked. </p>
<p>2 - Updated HTML and CSS files on local machine to include legend for Attack Densities and counter for top countries being attacked.
<h3>How?</h3>
<p>1 - I utilized GeoJSON repositories found online and created a coordinate dictionary for countries on the Attack Map.</p>
<p> - I created a function (findChoropleth) that takes an IP address's latitude-longitude data and parses through the previously mentioned coordinate dictionary to detect what country the IP address resides in.
<p> - I utilized Mapbox functions to create colored overlays that would be plotted at the location that the findChoropleth function returns.</p>
<p>2 - I created some containers and implemented some text editing options in the HTML and CSS files on local machine to get the legends and containers to display on the front end.</p> 
<h3>Results:</h3> 
<p>1 - Map is accurately generating overlays when alerts are plotted on the map. Currently only one overlay is being generated over Ohio because all alerts still point back to Cincinnati.</p>
<p>2 - Legend displays showing the range for each colored overlay and container displays showing top countries/states as source IP addresses.</p>
<h3>Reflection:<h3>
<p>Goal 1: <b>Success</b>- adding Choropleth functionality to the Attack Map will add more clarity to what specific countries are being affected by attacks.</p>
<p>Goal 2: <b>Fail</b>- Did not effectively utilize time to gain exposure to these two agents.</p>
<p>Goal 3: <b>Fail</b>- Did not effectively utilize time to study for AWS Practitioner Certification.</p>
<h3>Going Forward?<h3>
<h4>Goal 1:</h4>
<p> - I need to update some files on the non-prod server to make the Attack Map runnable and visible (a few of the necessary files are either not up-to-date with syntax or not reflecting changes made to the map during development)</p>
<p> - I need to have a new log source send logs to the Attack Map server for diversity in logs. Current potential log sources are Infoblox and NX Helix. 
<h4>Goal 2:</h4>
<p> - I will set dedicated time to gain a low-level understanding about Nifi and AWS Cloudwatch.
<h4>Goal 3:</h4>
<p> - I will set dedicated time to study up on AWS Practitioner Certification material.

<h1>Week 9</h1>
<p>(7/3/2019) - (7/10/2019)</p>
<h3>Goals for Week?<h3>
<p>Goal 1 - Finalize changes to non-prod Attack Map and update prod Attack Map.</p>
<p>Goal 2 - Create 5 mid-severity alerts and 5 high-severity alerts in Microsoft Cloud App Security (MCAS).</p>
<p>Goal 3 - Start work on TCP Load Balancer for non-prod Wazuh-Nifi in AWS.</p>
<p>Goal 4 - Gain exposure to Nifi and AWS Cloudwatch.</p>
<p>Goal 5 - Start studying AWS Practitioner material in preparation for certification.</p>
<h3>What have I done?</h3>
<p>1 - transferred files for updated Attack Map from local machine to non-prod server. Performed debugging and modified outdated syntax to make Attack Map on non-prod server runnable. </p>
<h3>How?</h3>
<p>1 - Used MobaXTerm to transfer files old files out and transfer new files in. Also used Moba to vim into files on server and make necessary changes to make Attack Map files runnable.
<h3>Results:</h3>
<p>1 - non-prod Attack Map is now runnable and is accurately displaying all updates made to its files.</p>
<h3>Reflection:</h3>
<p>Goal 1:</p>
<p>Goal 2:</p>
<p>Goal 3:</p>
<p>Goal 4:</p>
<p>Goal 5:</p>
<h3>Going Forward?</h3>
<h4>Goal 1:</h4>
<p>1 - I need to include GeoJSON border data for as many more countries as possible into map.js file and update Choropleth function to reflect these additions.</p>
<p>2 - I need to store Top Attack Density data somewhere other than map.js so that the data is not wiped when the HTML is refreshed.</p>
<p>3 - I need to update prod Attack Map using non-prod changes.</p>
<p>4 - I need to add a new source to the Attack Map for alert detection.</p>

