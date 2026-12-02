# Alex Leon project 3 writeup

The core idea of the project stayed consistent between the spec and now. We followed the guidelines outlined in the MVP and successfully created a restaurant waitlist program. When writing the spec doc we weren't 100% sure what stretch goals were going to be implemented, or how to complete them. Between then and now we have implemented the estimated wait time stretch goal, which estimates that on average a group will take 30 minutes to finish their meal and open up a table.

Separation of concerns represents how we contain failures when we have multiple moving parts in a larger project. The Model, View, and Controller classes ensure that when something goes wrong in our code it doesn't ruin everything else we have built, and allows us to quickly identify the source of the error based on which classes/ expected behaviors fail. 

Overall, MVC helped us structure the project and plan out how each piece would interact with the others. Separation of concerns was a big help when debugging and the MVC structure made it easy for me to look at the code at understand what piece is responsible for what action. At first, it was hard for me to implement the Controller.java class because I wasn't sure what should go in Controller vs. View. 
