Project Plan


1. Do Topic Modeling on Uniform Law
   1. Input TEXT VERSIONS of ALL Uniform Laws to perform Topic Modeling using the Mallet package.
   2. Input just the “black letter law” sections (take out comments, headers, etc) 
   3. Markup Uniform Law Documents into USLM (or a basic schema). This allows structural analysis.
   4. Add more semantic “type” of law to structural markup (Dazza to add this once there is a structural markup version to overlay and input the semantic additional characterizations onto).  
1. After initial tests with Uniform Law, start soon to input US Code and try to gather other “container” sizes cross-cutting the US Code like all common “scope” section or other content sections that are already in the markup.
2. Analytics to pursue: Look at correlation between topics and full law (single file).
   1.  Look at correlation between topics and legal section (eg “scope”) in all uniform laws.
   2.  Look at correlation between clusters of law (ie: legal subject) and topics.
1. Connect the topics to analytics on the 
   1. Propagation rate for laws through the states (enactment date data)
   2. The structural features of the law (complexity of section and subsection, or density of wording perhaps using a reading level analysis, or other structural measures) and the time period the law was drafted.  
1. Visually represent the results.


Optional Things to do:
* Prototype-Jam projects.
   * OIDC to Salesforce
   * Decision Tree matrix.
   * Prep work on Idea Engine to gather input for future development/testing
* Perform topic analysis on laws.
* Look at how the complexity of the law varies over topics or time.
* Investigate whether certain laws revea
* l different sentiments during certain time periods.


---
NOTE/COMMENT


I think topic analysis is very tied to what you choose to be the “document” because the relationships/correlations of words is created based on a document by document basis.  So the intelligent application of this data tool to the law will reflect a document boundary as a  “meaning container”  reflecting what the information is from a legal perspective.  Therefore, let’s look at the following three legal object classes because they give us three different types of containers with the same data set and because they cover three scales from little chunks of data (section of law size), to medium chunks (statute size) to larger chunks (field of law sized).[Dazza]