## Working with Issues

### DoR - Definition of Ready
An issue has to fullfill the following criteria in order to be "ready":

- [ ] short and concise name  
What is the main feature/improvement related to this issue?
- [ ] description  
Preferably in the form of a User Story: 
  * Who?
  * What?
  * Why?
- [ ] list of acceptance criteria  
// The issue name is also an acceptance criteria

Note: Before the issue is implemented a list of tasks that need to be done will be created. This is not needed for the defition of ready, though.

### DoD - Definition of Done
An issue that has been implemented/done has to fullfill the following criteria in order to be "done":

- [ ] all acceptance criteria need to be fullfilled
- [ ] all related tasks need to be done
- [ ] if possible the implementation logic should be automatically tested by unit tests (mainly to make sure future changes don't break the implementation)
- [ ] all implementation code is reviewed by another team member - ideally together with the author  
// We suggest to do code reviews on a daily basis for all implemented issues. To make this as easy as possible, every commit must have a reference to the issue using it's github id.
