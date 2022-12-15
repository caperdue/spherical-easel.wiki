## Abstract

Spherical Easel is a project started in 2020 with the goal to teach students from all ages about spherical geometry and allows for cloud based sharing. The geometry is composed of spherical points, lines, line segments, circles, and other objects on the unit sphere. A main component of Spherical Easel is the concept of constructions. In Spherical Easel, a construction is a drawing that the user creates via the web application. It could be a drawing consisting of points, lines, circles, etc. The front end of the application is built in Vue with Vuetify, and the backend utilizes Google Firebase for cloud components.

At the start of the semester, Spherical Easel was approximately about 50% complete. The team assisted in evolving Spherical Easel by making the user's experience better with new tools, improved user interaction flow, and improved customization of tools. More specifically, a number of added features have been added to the application, including a reworked notification system, an improved component to view the user's currently used tool, and shortcut tools that lay on the bottom left corner of the easel. Aside from these main features, there have been a number of improvements to clean up small bugs and code smells throughout the application.

## Introduction

The Spherical Easel application will give the user a blank spherical canvas that a variety of different tools can be used on. Some of these are creating circles, creating lines, and creating line segments. There are two places that the user can select these tools. One is in the toolbox on the left that has all of the available tools. The second is in the corners of the easel which have a couple basic tools including creating a circle, point, line segment, and creating a line. There are some tools that are grayed out for the user at the beginning because the conditions to use them have not been met yet. For example, if you only have a circle on the easel the measure triangle tool will be grayed out because there is no triangle available yet. Upon selecting a tool a pop up message will appear on the right side of the screen explaining what you can do with that tool. On the top left corner there will be a display with the tool name and the tool icon for whatever tool the user currently has selected. The application also gives the users the ability to save and load constructions. These constructions are essentially the drawings that users make on the easel. Constructions are stored in a Firebase database in two separate categories. There are public and private constructions. The private ones are only available to the user while the public ones anyone can load onto their easel from the constructions tab. 


## Spherical Easel

### Notification System

### Shortcut Component

### Current Tool Component

### Tools and Libraries
**Vue.js**
The team used Vue.js as our front end to help build components for the web user interface for Spherical Easel. Vue.js is a library built off of HTML, CSS, and JavaScript that helped the team build web components for the user to see.

**Vuetify**
On top of Vue.js, the team utilized the Vuetify framework to help build our user interfaces using Material Design. Vuetify can be considered an extension of Vue.js in that it is a component framework built off of Vue.js. Throughout the majority of the team's development, Vuetify was used to construct individual elements of the project and was utilized to create custom components throughout the application, such as the new `ShortcutIcon` component as well as the `CurrentToolSelection` component.

<img width="500" alt="Screenshot 2022-12-15 at 10 41 09 AM" src="https://user-images.githubusercontent.com/72278437/207903747-9c69d1c6-51d7-45b9-9892-a7224fb5edc2.png">

_Figure 0: Code sample of a Vuetify component_


**Firebase**
The team used Firebase which is responsible for holding constructions (work that the user has created) as well as user information. We utilized the existing database in Firebase to make backend changes for constructions for imported geometrical drawings within the Spherical Easel application. Firebase was be used as a tool for reference and testing as well as supporting importing construction drawings within the application.

<img width="800" alt="Screenshot 2022-12-15 at 10 42 10 AM" src="https://user-images.githubusercontent.com/72278437/207903983-e809af3e-33fd-47e3-85e6-0fd8f3d3aefa.png">

_Figure 0: Firebase console of Spherical Easel_

### Repository Organization and Management
The repository held for development is stored in a forked repository of the original Spherical Easel project. In there, the team kept a `main` branch to keep the code that reflects production. From the beginning of the semester, the team and sponsors agreed upon keeping a working project branch that holds the most stable version of features added by the team. This branch is called `capstone-fall-2022`. Any time a member of the team contributed to a feature, they would create a branch with a naming convention to detail the purpose of the development work. 

For added features that required new components, we added new files for each component to provide abstraction. For example, with the new Current Tool and Shortcut feature, the team organized these components into new files under `src/components`. This provided better organization throughout the development process and thus kept structure consistent with the current application's structure.

<img width="480" alt="Screenshot 2022-12-15 at 10 52 55 AM" src="https://user-images.githubusercontent.com/72278437/207907429-5b1a721a-c6d5-4cc9-867a-2e93c0592570.png">

_Figure 0: Example of component structure_

The team also routinely used ZenHub to track feature progress and what was going to be completed each sprint. The team found this effective and helped to ensure that features were getting completed given the timeline of the semester.


### Areas of Technical Growth


## Software Engineering Code of Ethics and Professional Practice

## Teamwork Reflection

## Conclusion
