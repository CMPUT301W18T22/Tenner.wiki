# Active Issues

ISSUE 8. Add Storyboard Action Labels - in progress, low priority.  

ISSUE 9. Define more precise timeline - ongoing, high priority.  

ISSUE 13. Add short description in javadoc for all methods - in progress, medium priority.  
ISSUE 14. Improve Unit Test - in progress, high priority.  
ISSUE 15. Write Good Intent Tests - in progress, high priority.  
ISSUE 16. Revamp release plan - in progress, medium priority.  


# Resolved Issues

ISSUE 1. Button & Menu Names - fixed 03/17  
ISSUE 2. Fix Related Artifacts Sections - fixed 03/17  
ISSUE 3. Use Case 6 Interpretation - fixed (removed) 03/17  
ISSUE 4. Confirm and Link Constraints - fixed 03/17  
ISSUE 5. Use Case 11 Implementation - fixed 03/17  
ISSUE 6. Vague Use Cases - fixed 03/17  
ISSUE 7. Use Case 24 Synchronization Fix - fixed 02/26.  
ISSUE 10. Location class fix in UML - fixed 03/18    
ISSUE 11. UML Not in Wiki - fixed 03/12.  
ISSUE 12. Unit tests need attention - fixed 03/30.  

## Part 2 Feedback

### Use Cases
**ISSUE 1** • Use cases should not mention any button/menu names (for example, UC 04 mentions that
the requestor selects ‘delete task’)  

**ISSUE 2** • Related artifacts section should refer to user story numbers and not use case names (for
example, UC 05 has incorrect information in this section)  

**ISSUE 3** • UC 06: I believe your interpretation is incorrect. A user cannot directly modify the status
of a task unless it has status ‘assigned’ – even then it can only be changed to
either be ‘done’ or ‘requested’. See use cases UC 07.01.01 and UC 07.02.01. An
example of how you would change the status of a task to ‘assigned’ would be in
accepting a bid, the change would occur automatically (with this behavior coded
into your app). Check with your customer (Dr. Wong).  

**ISSUE 4** • Use cases that make mention of constraints on the length/size of input must refer to the
user story containing this constraint in the related artifacts section (for example, UC 07
mentions that a username should be between 8 and 20 characters, so US 03.01.02 should
be mentioned in the related artifacts section). Please check all use cases for this problem.  

**ISSUE 5** • UC 11: Why must status be selected? Would it be better to just have it built into the
function that it only searches those tasks with status requested or bidded?  

**ISSUE 6** • Some use cases are a bit vague and could be more detailed (for example, you could add
US 03.01.03 to UC 07 so that the type of information required to input for user profile is
mentioned to be email and phone number, etc.)  

• UC 19, UC 20, UC 21:  Proper related artifacts missing (user story numbers), Should be no mention of button/menu names (See issues 1 and 2).  

**ISSUE 7** • UC 24:  Add synchronization once online to basic flow  


### Storyboard
Very well done, but you need to add action labels to the arrows indicating what
button/menu option was selected. **ISSUE 8**  

### Release Planning
**ISSUE 9** Could be a bit more detailed. You could breakdown the functionality into specific time
frames (for example: task basics in week 1, task details in week 2, etc  

### Glossary
• Good



## Part 3 Feedback

### OOAD (3/3)
**ISSUE 10** Location class missing address instance variable in UML (it is in the code)  
Excellent UML. Well-organized and fully detailed.  
**ISSUE 11** Your UML should appear in your wiki, not in the code section of GitHub.  

### Unit Testing (0/1)
**ISSUE 12**  
• BidTest class - You only test Java’s predefined getters and setters. You do not need to test basic
getters and setters.  
• TaskTest class - Again, many getters and setters are being tested. Some additional tests, but not
convincing.  
• LocationTest class - You only test Java’s basic getters and setters.  
• UserTest class - You only test Java’s basic getters and setters.  

**• Your tests do not run. I can see you are missing essential constructors!**  

o You do not have a bid constructor in your Bid class, yet you call a constructor in
TaskTest.testGetBid()  
o In TaskTest.testGetBid(), you call a constructor for a bid with no parameters, yet
the bid class has 3 instance variables. You need to handle how these instance
variables are set within the constructor in the Bid class. In your
TaskTest.testGetBid() method, you try to access these variables to check their
equality to those for returnedBid, but you have not set them!  
o You do not have a Task constructor in your Task class, yet you call a constructor
in TaskTest.testGetBid()  
o The same thing applies to the following methods:
* § TaskTest.testDeleteBid()
* § TaskTest.testAddBid()
* § TaskTest.testHasBid()
* § TaskTest.testGetLocation()
* § TaskTest.testSetLocation()
* § … (plus many more)

Individual Task and Peer Review Forms (-0.5/0)
**• Only five members submitted peer review forms. One member did not submit.**

## Part 4 Feedback

###Code Documentation  
**ISSUE 13** Some of your Javadoc is missing a short description; please add this all your methods for project part 5.  

###Test Cases    
**ISSUE 14**• Unit tests mostly getters/setters.  
**ISSUE 15**• No intent tests.  

Release Planning (0.5/1)  
**ISSUE 16** • Unrealistic planning. You are covering use cases 13 – 32 in the final phase of the project.
You are doing JUnit testing in the final phase. The work should have been split up better
between phases, tackling harder use cases in project part 4 and continuously doing JUnit
testing, rather than leaving so many (potentially harder) use cases to the final project part.