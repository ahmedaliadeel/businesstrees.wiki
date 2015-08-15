# Business Trees
This documentation is work in progress.!!!

## Background
BusinessTrees is not a formal term, I just coined it to describe an alternative hierarchical tree form for describing and executing business processes. May be something like it may have already been invented but I may not know about it.

## Inspiration
I have a small background in game development and Behavior Trees are very popular AI system these days. I was also interested in BPMN 2.0 based business process modelling and execution. From an average business application designer's perspective I found that learning BPMN 2.0 or Behavior Tree are relativity big undertaking to understand and work with. I also had an understanding that certain type of Graphs can be expresses in hierarchical form. So if Business Process can be modeled as Graphs, a certain subset of it can also be expressed as Hierarchical Trees. I have inspiration from from Behavior-Trees, Finite State Machines and Hierarchical Task Network Planning and Goal Oriented Planning also. Some BPMN modelling tools can also show the graph as a tree.

## How it works or supposed to work?
Imagine a Music player app that traverses a folder full of songs and plays it in order as they appear.

### Music app
.\
.\song-a.mp3
.\song-b.mp3
.\rock\song-c.mp3
.\rock\song-d.mp3
.\song-e.mp3

The songs will be played as they appear in a serial flow one by one.

### Slideshow/Presentation app
Think about a Slideshow/Presentation application.

Slide01: Welcome
Slide02: Title
Slide03: Ask Question? Are you Graduate? Yes/No
         YES: Goto->Slide05
Slide04: We dont like non-graduates...
Slide05: Welcome literate people... 
Slide06: The End, Thanks

Some presentation making apps like MS PowerPoint have decent amount of flow control in it.




## Applications for BusinessTrees
You can make anything which require some kind of flow control either fixed or data-driven.
* Survey Desinger
* Application Tracking System
* Forms & Report system
* Form Wizards
* Approval Systems

## Implementation
Now a days I have little time for experiments, you can make an implementation for business trees if you want to.

Copyrights
Apache 2.0