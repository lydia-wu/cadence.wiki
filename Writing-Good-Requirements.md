Writing Good Requirements
Good requirements are necessary and practical-Clearly state how these requirements will be met
Need can be found by asking: “What could possibly happen if we do not meet the requirement?”
The requirements focus on the WHY aspect: The question of “why we need the requirement can clarify the confusion of “how” it will be implemented, which is not the targeted ask.
The requirements lye in the capability of the tool/product and what the stakeholder wants to accomplish, not by stating implementation
Let’s ask the question of why for our four stakeholder requirements:
Requirements use shall
Why shall we be using an open-source repository?
Why shall we ingest CSV data files that indicate events and to transcribe one form of component data and relate it to another component?
Why shall terminology be used  by team members and implemented to the product?
Why are we defining a normal operating range? How beneficial is this range to both the product and client?

Write requirements in the form: The system shall provide x degrees of freedom or y log files per repository
The system shall return data in the form of the predetermined list of jargon approved by the client 
Use verifiable words i.e. use words that have a quantifiable/measurable element that can be used to prove accurate with the set of requirement criteria

Follow the following requirement checklist to ensure that we have the right qualitative questions going into our decision gate 01. This will ensure every aspect of the topic is being considered, not just the obvious aspects:
Functional · Reliability
•
Performance · Maintainability
•
Interface · Operability
•
Environment · Safety
•
Facility ·  Regulatory
•
Transportation · Security
•
Deployment · Privacy
•
Training · Design constraints
•
Personnel

The requirements field identifies the practicality and the necessity for an aspect of a product, say: monitoring of a product's heartbeat through SMS-communication. Although this would be a cool way to identify what went wrong with the product and what aspects were functioning properly, it is not cost-effective or even necessary.

The cost of the requirement should be measured as well as the need to define stringent criteria i.e. Does this aspect about the project require an exact measurement or is there room for error?

ID
Name
Description
Rationale
Originator
Priority



































































































Questions for Mr. Stansell:
Define standard when you describe “the tools ability to connect to key system metric data in a standard way”
Why is post-processing of files necessary/requested for this project?
Why should we be timestamping events in our log file?
Why should we be linking various aspects of the data: SIM ID & Device ID through a file that connects the two for the tool to use?
Why does monitoring the system's heartbeat need a “certain class of acceptable input”?
Sub Requirement of standard way to collect data
What purpose will the selected use of terminology serve in our project: Product → Engineer or Engineer → Engineer? Why should this be connected with defining what is “normal” as opposed to merely investigating ingested data?

Engineer to engineer, engineer to customer and standards to engineer as well.
We will want to acclimate the client as well as the customer to certain terms that they can identify as familiar. 
These terms can be defined in the standards and we want to align them.

Can I make “the tool operator’s ability to inform the customer where there are deviations occurring outside expected behavior” a requirement?





Lydia’s Response:
1. I like this question. we need some concrete definitions for "`key system metric data`", "`standard way`" and "`ability to connect`" 

“Anything important for the operation of the system”

Standard that meets our goals and a method that we can adopt to reuse ourselves to engage customers. *Defining the Standards* 
Acquire Analyze and Advise connect each requirement 

2. Do we have a definition of "post-processing"?  If "post processing" = "processing after we have received it and before we funnel it into our tool", then the reason we need to do it is to make our input data uniform. If `"post processing" = "processing the file after we've analyzed the data"`, then the reason we need to do it is to communicate our output data to the client. It may mean something other than those two things though

Post Processing: The minimum viable-Post(after the device has communicated and the events are finished) we can post process the trace files and log files 
This is occurring in Power BI when ingesting info after an operation has been performed

3. The reason that comes to mind is that time is a great source of truth when timestamping is done correctly. If we get wonky data, timestamping when we've received it can clue us into the fact that it's wonky. For example, at noon you'd expect a lot of water to be pumped because that's a meal time, so contextually seeing a value of "100 litres" makes sense; however, if we get a value of "100 litres" at 2am, and there's nothing surrounding it, there may be cause for concern that something is broken.

Revised Question: Timestamp events in log files in order to create a source of truth and affirmation that the product is functioning correctly. This will enable Team 03 to ingest and categorize data that is reliable and an accurate depiction of processes surrounding the product i.e. this will enable team 03 to monitor the system heartbeat with accurate data

4. This is a good question; to flesh it out, we can also ask, "to what extent are we expected to link it"? In my mind I think of it as how many cables we're expected to be connecting---bare minimum of one, just indicating that there's a relationship? Are we passing data? Are we setting up a co-dependent system where we are forced to wait on different things?

Lookup table/database of device ID and SIM ID:  “When we receive data from the carrier we need to know what SIM ID was inserted in that device ID.” 

There are other aspects of this as well: Device ID is connected to wireless sensor for example, and we need to be able to associate the device ID that it is reading from as this is paramount for diagnosis of system functionality


**5. This is actually the key question that our capstone was made to address I think. This is the golden question. Part of brainstorming that will happen tomorrow (Wed) will be attempting to name these classes. The client doesn't actually want to know what's up with all of his units--he just wants to know what's broken and how broken it is so that he can fix what he needs to fix. It's our job to determine those thresholds and communicate them as succinctly as possible



6. Looking forward to his answer for this one. The second part of question 5 is really valuable to consider. It's all contextual, right? Like an engineer would want to know data that a VP wouldn't, and vice versa--so we need to know *who* is looking at the data and *why* in order to serve them best with what we're reporting.

Create a defined set of terminology such that all team members regardless of their role, will be able to understand and describe analytical data provided by the product. 


