If we used explicit visualization knowledge, how much more cheaply could we make visualizations, and how much better would they be?

Visualizations are useful and ubiquitous. 
* They are *useful* because they enable insights and facilitate communication. Visualizations increase our understanding of the world and help us make better decisions.
* They are *ubiquitous* because they are used within virtually every intellectual human endeavor, from informal personal decisions to formal scientific study. Visualizations can also stand through time to be referenced (and re-referenced) by various audiences with objectives that vary through time. 

Because visualizations provide so much value to so many people, it stands to reason that **it should be as easy as possible to make the most effective visualizations for the task at hand**. Conversely, when fewer people are able to create visualizations and they expend more time to create poorer results, a degree of intellectual progress is lost. Because the need for visualization is so ubiquitous, *any* inefficiency or inadequacy or inaccessibility of *any* approach compounds to amass a **profound intellectual debt**. The cost of this intellectual debt is a poorer understanding of the world and thus poorer decision making about how to affect its future.

#### Inefficiencies in visualization design

Ultimately, visualization design is a struggle to understand the world. Thus, any approach to the design and creation of a visualization should be evaluated according to *how many* people are enabled to earn *how much* progress within *their own* intellectual pursuits. To explore the causes of inefficiencies, we distinguish five roles inherently involved in the visualization design and creation process:

* the data producer, 
* the domain expert, 
* the visualization designer, 
* the visualization implementer, and 
* the audience.

These five roles can be used to frame a visualization design effort so that we can find, understand, and fix sources of inefficiency. In the simplest case, consider a single person serving all five roles, i.e., 

* she created the data, so she knows what the data represent; 
* she is an expert in the topic, so she understands the content;
* she knows the tradeoffs of the many visual techniques that can be applied, so she can select the appropriate visual strategy;
* she knows the technologies that create visualizations, so she can implement the desired visual strategy; and
* she *is* the audience, so she knows how to interpret the visualization and the tasks that she needs to perform; 

In many ways, this simplest case is an ideal situation. If one person proficiently fulfills all roles in a visualization effort, the cost required to communicate among those roles is minimized. Problems arise, however, in the much more common cases where these five roles are fulfilled by different individuals. Consider a second (relatively simple) case where two individuals proficiently fulfill the same five roles. For example, when a researcher provides field data to another colleague in the same research group, who then creates a visualization for his own purpose. The difference between this case and the previous one is illustrated below.

<img src="https://raw.github.com/timrdf/prizms/master/doc/visual-design-roles-2.png" width="700px" alt="Simplest and relatively simple cases for the fulfillment of roles in visualization creation"/>

    Figure 1: Two cases are relatively simple because the same individual fulfill all or most of the five roles.

In this second case, the costs remain relatively small, since the visualization designer *is* the audience of the visualization result, and both the designer and the audience are domain experts familiar with the original data (i.e., they are the same person). In a third case (illustrated below), we can consider a more complex situation where five distinct individuals each fulfill the five different roles. Surely, the cost to produce the same visualization as in the previous two cases would be greater.

<img src="https://raw.github.com/timrdf/prizms/master/doc/visual-design-roles-3.png" width="700px" alt="Simplest and relatively simple cases for the fulfillment of roles in visualization creation"/>

    Figure 2: A third case is more costly when distinct individuals fulfill each of the five roles.

Comparing these three cases convinces us that the source of inefficiency is the transition between and among different individuals that serve different roles within the visualization creation process.

#### Exchanging models is costly

The fundamental purpose of visualization is to communicate, and shared domain models are at the core of communication. Visualizations are frequently discussed and treated in qualitatively different ways than the data from which they are constructed. At a fundamental level, there is very little difference between data and their visualizations. While a visualization is being designed, visualization design implicitly involves the development of models for the domain of analysis. Often, visualization models of the domain are created in spite of the data's model of the domain, instead of as a complement to it. Visualization implementations impute meaning into the underlying data, whilst leaving the original data just as meaningless as it was for the next use. Data manipulation is an inherent part of creating visualizations, but is virtually never a first class entity in the discussions of the visualization community.

Clearly, the work from the visualization community shows that there are many possibilities and considerations. But how can a single small contribution impact the largest possible community?

```
\sum model exchange
```

#### Approach

If explicit visualization knowledge were used, the number of model exchanges would be reduced and thus would reduce the cost to create visualizations.

Prizms is a data ecosystem built around the hypothesis that *really good visualizations* can be created faster and more easily when the data being visualized is *really well structured*. Prizms attempts to break the traditional visualization development paradigm by generating visuals in a "pull forward" fashion that does not require direct user action. When visualizations come "for free", users can spend more time focusing on their current objectives in their problem domain.

Although Prizms' lofty objectives can provide end users with a valuable service, Prizms more importantly stands as a reflection of the visualization community's state-of-practice in open and actionable visualization knowledge.

#### Technology Components

* CKAN
* csv2rdf4lod-automation
* PROV-O + PML-3
* DataFAQS
* LODSPeakr
* d3.js (qb.js?)
* RH's cognitive modeling system

Linked Data and semantic web throughout. Pump primed with comprehensive analysis of visualization community:
* papers
* implementations, data
* people (affiliations, graduations, transitions to new affiliations, collaborations)
* attended conferences

<img src="https://raw.github.com/timrdf/prizms/master/doc/technology-components.png" width="700px" alt="Prisms system architecture"/>

    Figure 3: Architecture diagram of Prizms.

#### Contributions

The contributions of this work are focused towards four relatively distinct communities.

For the visualization community:
* Convince them that their current socio-technical practices do not scale.
* Demonstrate to them how new socio-technical practices can accelerate progress in their field.
* Inspire action from them to adopt newer socio-technical practices.

For the semantic web community:
* Comprehensive information about the state-of-art within the visualization community.
* Demonstrate the application of the state-of-actinable-practice within the visualization community.
* Demonstrate the application of Linked Data and semantic web principles to a comprehensive, real-world problem.

For the provenance community:
* Demonstrate the use of provenance within a loosely-coupled data ecosystem.
* Characterizations of the problems and development of solutions.

For the cognitive science community:
* Demonstrate how Linked Data can enable presumption-free working memory and more adaptive cognitive agents.
* Apply cognitive modeling to real-world problems.

#### Related work

* Many eyes is not open
* Tableaux is not open
* VIVO looks at academic publication network (reuse their ontology - and system?)
* http://lists.okfn.org/pipermail/ckan-dev/2012-November/003369.html
* The [naked objects pattern](http://en.wikipedia.org/wiki/Naked_objects) - Based on the premise that if you have a good enough domain model, the user interface can simply be a reflection of this domain model; and that if you require the user interface to be a direct reflection of the domain model then this will force the design of a better domain model. [Dan Haywood's book](http://pragprog.com/book/dhnako/domain-driven-design-using-naked-objects)