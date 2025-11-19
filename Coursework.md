# Coursework task

Your robot is going to do a treasure hunt! Your robot will explore a known area to find objects and report on their location. The maximum running time for your robot will be 5 minutes, and the robot’s performance will be graded based on its behaviour during those 5 minutes. 

Your robot should, at minimum:
* Explore the area 
* Find the specified objects 
* Avoid the specified areas 
* Behave safely and sensibly 

You will be required to demonstrate your solution in simulation. You may also demonstrate your solution on the real robot for bonus marks (more information in the "Extra information" section). 

The map and objects for the simulation will be released shortly. You can assume the same arena layout as it is currently for the real robot element, and we are 3D printing some objects for your robot to find (these will also be available shortly). 

# Deadlines

**The due date for the code component is Sunday 7th December 2025 (23:59 GMT).** You will need to submit your code to your team’s GitLab repository; you should submit a buildable ROS2 package or packages. You will also need to submit a video of your robot running in simulation (for moderation purposes) to GitLab. Code will be marked on style (both Python and ROS conventions) and quality.

**Demonstrations will be scheduled between the 8th and the 12th of December.** If you wish to participate for the bonus marks, you will HAVE to run your robot in the real world – and we will only accept a bonus mark submission if your robot is ready to demonstrate on the day (e.g. no more tuning time!). We will record your time to find all the objects in the scene. Marks will be allocated based on performance, i.e., 10 bonus marks are awarded to the fastest 10% of robots, 9 bonus marks are awarded to the next fastest 10% of robots, down to the slowest 10% receiving 1 bonus mark. 

**The report component is due on 23rd December.** You will need to upload your report to Moodle via the submission link in the “Assessment” section. The report should be mostly technical, explaining the system overall and providing detail on your specific contributions. The report should detail your role in the team, what elements you worked on, and a short reflection of your performance. It should, at minimum, answer the following questions:
* What was your role on the team?
* How does your robot's system work overall?
* What were your individual contributions and how did you implement them?
* How did you test, tune, evaluate, and integrate your parts of the solution?
* How did you manage the teamwork element?
* Are you happy with your robot’s performance, or is there anything you’d do differently?

**Your report should also include a peer review at the end.** You should include:
* Your team-mate's name(s) 
* A score from 0 – 5, reflecting their performance as a team-mate 

# Extra information 

The coursework is marked out of 100, and is worth 97% of the module. We will then add the marks you got for the minitasks (worth up to 3%) for your final grade. 

There are 10 bonus marks available for the performance of your solution on the real robot, however the module remains capped at 100%.

There are three components to this coursework:
* System demonstration, either in simulation or on the robot, as a team (40%)
* Code submission (as a team, but you will receive individual marks for your contribution: 20%)
* Individual report (40%)

You MUST attend your demonstration in person. Failure to do so will result in a failure for the demonstration component. If you cannot make your demonstration for any reason (e.g., sickness) then you must let the module convenors (and your team-mate!) know as soon as possible and submit an EC.  

## Marking 
We are asked every year “how do I get a pass/a First/any other grade” because our coursework is intentionally open-ended. The mark scheme allows us to grade students based on their contribution and creativity, and their willingness to implement and explore functionality beyond the minitasks. 

Combining the minitasks to create a robot strategy for the treasure hunt will likely get you a pass mark (~50%). Accessing grades higher than the pass mark will require you to implement functionality beyond what is in the minitasks. For example, you may choose to focus on developing a comprehensive exploration strategy (without or combining with the use of the ROS2 Navigation Stack), or creating your own map with embedded information as your one “big improvement”; or you may make some fine-tuning changes to the costmap, colour detection, and exploration for a collection of “smaller” improvements in many areas to overall optimise your solution. 

If you have any concerns about what may or may not be a viable solution for the coursework, please let us know – however, we cannot give you pre-marks. E.g. we cannot say “If you implement Frontiers you will definitely get over 70” because we mark the whole solution holistically, including how you implement your part, how well the solution works overall, and how well you can demonstrate your work in the demonstration. 

## Generative AI policy
We recognise that AI coding tools are becoming more prevalent. You have permission to use generative AI tools as a **resource**, in the same way you might use a resource like StackOverflow. 

You **should not** copy and paste large chunks of code from any AI tool, this constitutes false authorship and is an **academic offence**. If you cannot answer questions in your code demonstration about the code you have submitted, or use an excuse like "I got this from ChatGPT, I don't understand it" then you **will receive a mark of zero**. 

It is **not acceptable to use any AI tool to write your report**. Your report must be entirely in your own words. We will not penalise minor spelling and grammar mistakes. 

# Marks breakdown
Code is marked individually and is worth 20 marks. You get 5 marks each for:
* Following Python coding conventions
* Following ROS2 coding and package conventions
* Documentation (e.g. readme) and commenting
* Submitting a buildable ROS2 package(s)

The demonstration/viva is marked as a team, and is worth 40 marks. We will mark your robot's exploration (worth 10 marks), vision (worth 10 marks), and the overall solution integrity (worth 20 marks). 

Exploration includes, but is not limited to:
* How complex or simple is the robot's exploration strategy
* Can the robot maximise areas explored, and/or prioritise exploring new areas
* Does the robot mark potential areas of interest to visit, and can it avoid given areas

Vision includes, but is not limited to:
* The accuracy of the robot's vision system in detecting and reporting objects
* Can the robot avoid areas it shouldn't go into 
* The complexity of the vision strategy 

Solution integrity covers how well the system works as a whole, and includes (but is not limited to): 
* Does the robot use a sensible behaviour structure?
* Can the robot find and report all objects
* Does the robot fail safely, and how are errors handledd
* How well are ROS2 tools used and integrated
* Does the robot find the objects in a timely manner

The final report is individual and is worth 40 marks. You will be provided an optional template to use. You are graded on:
* Communicating an overview of the whole system and detailing the parts you worked on (including testing, tuning, and integration) - 15 marks
* An explanation of the team management strategy and team-working plan, including how you integrated your solution together - 10 marks
* Providing a reflection on the project, including how you worked as a team-mate, if you would do anything differently, and potential future improvements - 10 marks
* Sensible and consistent formatting, clear diagrams, references where appropriate - 5 marks
* You should also provide a peer review for your team-mates, from 0 to 5, at the end of your report