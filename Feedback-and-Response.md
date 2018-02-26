# Active Issues

ISSUE 1. Button & Menu Names - getting clarification.  
ISSUE 2. Fix Related Artifacts Sections - in progress, low priority.  
ISSUE 3. Use Case 6 Interpretation - to discuss, high priority.  
ISSUE 4. Confirm and Link Constraints - in progress, medium priority.  
ISSUE 5. Use Case 11 Implementation - to discuss, high priority.  
ISSUE 6. Vague Use Cases - in progress, medium priority.  

ISSUE 8. Add Storyboard Action Labels - in progress, low priority.  

ISSUE 9. Define more precise timeline - to discuss, high priority.  

# Resolved Issues

ISSUE 7. Use Case 24 Synchronization Fix - fixed 02/26.   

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