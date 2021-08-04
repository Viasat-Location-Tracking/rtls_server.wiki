# Code and Documentation
The code for the RTLS web server as well as our documentation is stored here in GitHub. We recommend only using the main branch and only creating branches if you know what you're doing. 

These documents are designed to provide an overview of what has been built and developed so far with some guidance for further development. Continue reading for more detailed planning documents


# Google Drive

[Link to Drive](https://drive.google.com/drive/folders/1dxzLsGOuxGasvajfKxMPU7GTJFouZFXh?usp=sharing)

Drive was where we stored most of our documents that we created and the meeting minutes we took. Here's a mostly complete list of what is there:
* [Flowcharts](https://github.com/Viasat-Location-Tracking/rtls_server/wiki/Document-Locations#flowcharts)*
* [Wireframes](https://github.com/Viasat-Location-Tracking/rtls_server/wiki/Document-Locations#wireframes)*
* [Metrics and Calculations](https://github.com/Viasat-Location-Tracking/rtls_server/wiki/Document-Locations#metrics-and-calculations)*
* [Progress Reports/Meeting Minutes](https://github.com/Viasat-Location-Tracking/rtls_server/wiki/Document-Locations#metrics-and-calculations)
* Presentations
* Final Report
* Class Deliverables 
* [Lab layout Drawings](https://github.com/Viasat-Location-Tracking/rtls_server/wiki/Document-Locations#lab-layout-drawings)*
* Recorded Meetings

*More information below

## Overview
There will be lots of documents created throughout the process and we recommend keeping them in the Drive folder both for backup/redundancy reasons and for collaboration reasons. For stuff like charts, we uploaded the Visio/Vectorworks files as well as the PDF/JPG/PNG so anyone could access them even if they didn't have the software installed. We also archived previous quarter's documents to keep it organized. 

### **To be added to the drive, [contact John Takiff](mailto:john.takiff@gmail.com)**


## Flowcharts
The flowcharts were created in Visio. The most recent revision is 3. There are 2 "Website Design Ideas Flowcharts". Flowchart 1 was our original idea to organize the website. It focuses more on the deliverables and features of the website. Its a good guide for development but not the best for how the design of the site should be. Flowchart 2 was a revision after presenting Flowchart 1. It focuses on the people who will use the system and is a better guide for how the website should be laid out and how it should function. The 3 categories (performance, Quality, and Move) seen are for grouping similar features. This was more for presenting the flowchart rather than how the website should be organized. This flowchart is where the different tabs come from on the website. 

There is also a data flow diagram in the flowcharts folder. This describes how the data is flowing throughout the different pieces of the web server. It starts with the UDP stream from the QPE and shows the different pages, how the data is stored, and the different pieces that are working to create what the user sees on screen. While this is a fairly detailed document, its more meant for presentations to explain how the system works. 

## Wireframes
The wireframes were made in Canva (I believe) and show an outline of the different buttons, gauges, and charts of each page. They're a good guide for how the website should be laid out but can be changed if new features immerge. As development continues, it would probably be a good idea to update these. 

## Metrics and Calculations
This is a very important document. It includes all of the IE metrics Viasat wants included on their dashboard. This document outlines the metrics, describes what the metric is, and then how we envisioned calculating the metric. Its a very detailed document that describes the methods we would want written for calculating or returning the value of each metric. This also helped bridge the gab between the IE half of our team and the CS half of the team. Sadly, no code for any of the calculations was written in time.

This document also includes the headers for the clinic table. 

## Meeting Minutes
**I cannot emphasize this enough: have one or more people take meeting minutes at every meeting and INCLUDE a description of what each person is going to accomplish and exactly when.** For example, 'John is going to have the Document Locations wiki page done by Aug 9th.' 
Having a record like this saved us multiple times. When we ran into problem with the administration, we had a record of when we finished certain documents. When we had busy weeks, we could look back at what we were doing to regain momentum. When we had questions for our sponsor, they were written down so nobody forgot to ask something. 

## Lab Layout Drawings
The lab layout drawings were created in Vectorworks (you can get a free educational license) and are fairly accurate. The wall dimensions were measured with a laser tape measure and the position of the conveyor is fairly accurate but was measure with a normal tape measure. There shouldn't be much you need to change with this but the original files are in the drive if dimensions are needed. 
*The conveyor measurements were taken before Dawson started his project, though I don't believe they changed significantly

(Written by John Takiff)