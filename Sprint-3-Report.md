## Intended Progress

Spherical Easel's third sprint mostly focused on reworking the notifications system, changing the way the current tool is displayed, and creating a new tab for displaying constructions

For Carly, the goal of this sprint was to finalize the work in the notifications feature which took up the whole sprint. This included the UI changes as well as additional back end work to rework individual components of the messaging system, including a component named MessageBox that is responsible for handling Spherical Easel's messaging logic.

For Alek, the goal of this sprint was to modify how the display of the current tool worked. This included changing the location of the message, some additional logic for the longer messages, and getting an icon for the tool selected to appear and to change depending on what was selected. This is almost done and will be finished and expanded upon during the next sprint. 

For Gabe, the goal of this sprint was to create a new tab for the constructions in order to create a hierarchy of folders. For this sprint it would primarily be front end work to display the constructions with a new Vuetify component, Treeview. This component would allow searching by the title of each construction and would later allow for creating new folders by the user.

## Progress Reflection
Carly believes that the work that has been completed so far is mostly on track with the expected deadlines of the team's planned epics. Despite some scope creep in the beginning, she believes the team has managed well despite scope changes and expects most of the functionality planned will be completed as expected. She is happy with working with the sponsors and believe good collaboration is picking up with the team. Development work has been a great learning experience for her while working on the Spherical Easel project.

Alek believes that the work so far has been going well and our progress is on track for what is planned. He still gets a little lost and confused in the codebase, but overall he is understanding how it works better and the project is going well. He believes that the collaboration and cooperation between the group and the sponsors is going well also. The lesson most learned during this sprint is about asking for help early if you get stuck because someone else might have a solution. 

Gabe believes that most of the work has been going well with the team and the sponsors, but he needs to manage deadlines better. With priorities often shifting after sponsor meetings, work that needed to be done would potentially change in the middle of the sprint. Besides that, communication and cooperation have been going well with the team and he was able to make good progress with his tasks. Understanding the codebase has been difficult at times, but he has been able to learn a lot in the process.

## Problems Encountered
For Carly, there were some issues in finalizing some of the notifications refactoring. Some of the existing logic in the UI for the side panel where the notifications are supposed to live was a bit confusing. However, after spending some time looking into it, she managed to find a good solution to incorporate the notifications into one of the side panels on Spherical Easel. Another issue was figuring out how to incorporate some translations into the notifications. She fixed this by making sure that individual segments of the messages were translated individually instead of hard coding them. This allowed her to learn more about an existing Vue library that Spherical Easel uses to handle translations. 

Alek had a couple of issues that he ran into with a varying degree of impact on his progress for the project. The first, which was able to be fixed pretty quickly, was a git issue that prevented him from accessing the capstone-fall-2022 branch of the project. The largest issue that he ran into with the progress this sprint was with the inclusion of an icon that would change when another tool is pressed. Due to the lack of knowledge with some of the codebase, he spent a lot of time trying to get that to work. However, speaking to the group in a group meeting, there was a fairly easy solution to the issue that would have saved a lot of time if asked earlier. 

For Gabe, reformatting the new constructions tab led to some issues with getting it to work with Vuetify Treeview, but in the end he was able to get it working. Attempting to develop the new constructions tab without fully understanding how the constructions worked delayed his completion of his tasks, but after taking the time to understand how the code worked he was able to finish his tasks. Another issue that he encountered was development on his laptop. He needed to take more time than expected to get the repository working on the other machine that could have been dedicated to developing on his main desktop.

## Projected Progress
Carly believes that the progress of the project is going quite well. Even though the team's Sprint 4 was designated mainly to polish new features, she believes that the remainder of that sprint will be dedicated to working on the constructions epic that was planned earlier in the project. She expects that the workload will be divided more evenly as the team finishes up current tasks to take on more of the construction feature. She expects that we should be able to complete most of the tasks that were planned in terms of development work in the next sprint. Based on the feedback from our sponsors, she thinks the work flow is working well with the team.

Alek believes that the project is going well so far, but he thinks that he will need to put more time and effort into the next sprint to get his tasks done in a reasonable time. As some of the current tasks and all of the research about the codebase should be wrapping up, the division of the workload should be better for the upcoming sprints. Because of this, most of the tasks for the upcoming sprints should be able to be completed.

Gabe believes that the project has mostly been going well, but that he needs to start working on his tasks earlier to budget time for any issues that come up in the process. The next sprint will mostly be spent finishing and polishing the new constructions tab which needs work done in Firebase to get the full functionality that the sponsors desire. He expects that he should be able to complete his expected tasks for the next sprint.

## Update of Burndown Chart
<img width="972" alt="Screen Shot 2022-11-02 at 6 20 14 PM" src="https://user-images.githubusercontent.com/72278437/199613563-c8f25b42-afad-4e11-9333-49e6b9f8480a.png">


The burndown chart for this sprint showed steady progression, but left a bit to be desired at the end. One issue that was intended for this sprint was not completed until the day after the sprint ended. The goal for next sprint will be to continue with the steady progression that we saw this sprint, but to complete more issues instead of pushing them back to the next sprint.

## Teamwork Reflections
Between Gabe, Alek, and Carly, the team has been working well in order to accomplish the goals outlined by our sponsors. The team has also gotten a chance to collaborate weekly in meetings and coordinate with sponsors well. It seems that the current workflow is contributing to the success of the team. The team has seen an increased effort in ZenHub contributions which have been helpful for the team in tracking overall progress.  


## Conclusion
Overall, the team closed the following issues this sprint: Creating an icon for dismissed notifications, implementing the zig zag feature, unifying ToolButton notifications with MessageBox, researching Eventbus and Snackbar components, and reformatting constructions with Treeview. The progress made this sprint was good and impactful new features were implemented. Communication and cooperation between the team and the sponsors has been effective in progressing the state of the project.

