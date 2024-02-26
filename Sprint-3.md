## Planning

The initial plan for Sprint 3 is to work on all issues labeled ~"Sprint 3".

In large this includes, but is not limited to:

- Remaking the GUI for the Android app to follow a proper design. We decided to use Material UI for that purpose.
- Refining the pipeline to be faster and adding more tests to cover as much of the code as possible.
- Revisiting any or all parts of the Android app codebase to ensure it is in pristine condition before the project ends.
- Tidying up any final remarks that we discover on the WIO terminal side of things. Since we have implemented the main functionality that we initially desired, no new major features will be added.
- Making sure all documentation is up to date (readme, wiki, etc) and creating needed or helpful diagrams.

## Scope

The list of the issues we worked on during Sprint 3 can be found [here.](https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/milestones/3)

Any issue that was not crucial to complete and would have taken to much time, have been labeled ~"out-of-scope".

## Challenges and Lessons learned

- **Testing:** We tried implementing unit tests for java, but we were not able too for multiple reasons. Mainly because we encountered a lot of issues when trying to run the tests. This could have been solved with time but as we started to reach the end of the project, we decided to scrap this.

- **Pipeline:** We were not able to set up the emulator to run the instrumentation tests (Espresso tests for the UI). For some reason the GitLab runner shell executor was not able to find it, even though it was installed. We would have liked to have this implemented before project end but due to time limitation we had to scrap this as well.

- **MQTT:** We noticed delays when publishing the settings from the App to the Wio Terminal. This would occur since the broker would buffer the publishing to the Wio Terminal with a few seconds each. To solve this we are now instead using a single publish containing all information at once and then doing string manipulations on the Wio to update each variable with the corresponding value.

## Learning outcomes

1. **Importance of Code Reviewing**

   - Knowing that someone else will review your code before merging forces you to follow good coding principles and having well thought out comments. As the system has grown larger we can appriecate that each detail was well crafted which eases the process of reusing or going back to old code.

2. **Solving Merge Conflicts**

   - Many people working on the same system will inevitably lead to merge conflicts. Having experienced this first hand in the project and solving them has given us wisdom how to better tackle this in the future. Being aspiring Software Engineers this will most definitely be a handy tool to have in the toolkit.

## Video demo
[Sprint 3 demo](https://www.youtube.com/watch?v=5KdoOFKNgRQ)