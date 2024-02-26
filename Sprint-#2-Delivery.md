## Planning

The initial plan for Sprint 2 is to work on all issues labelled ~"Sprint 2".

In large this includes, but not limited to:

- Setting up continuous integration and creating tests for our already deployed code.
- Adding missing logic for setting acceptable/maximum values for all the sensors readings.
- Designing and implementing a proper GUI for the WIO terminal.
- Implementing the already designed GUI for the Android app.

## Scope

For Sprint 2 we have achieved all of our planned milestones mentioned in the planning part.
<br>That includes but is not limited to: 
- Setting up CI.
- Being able to set maximum values.
- GUI for both WIO and app.

The list of the issues we worked on and fully completed during Sprint 2 can be found [here.](https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/milestones/2)
<br>Additional requirements that we have started working on include the following: #51


## Challenges and Lessons learned

- **Android studio:** We wanted to be able to store values locally on the android app for when maximum values were set but were unsure about how to tackle this since we are not experienced in android development. The easy solution was using the "Shared Preferences" interface which is an inbuilt library that is used to save simple values. Since we just wanted to save a couple of integers this was perfect for us.

- **Wio GUI:** Library incompatibility between the rpcWifi and TFT_ePsi in the sense that both together require more RAM than what is available on the WIO terminal. Took a long time to figure out why we could draw sprites in stand-alone projects but not within our own repository. By method of exclusion and talking with other groups we realized that it was simply impossible to use them together. Therefore, we had to fall back to using regular drawings on the screen, even though it forces the display to flash on every update.

-  **Testing:** For this sprint we started implementing tests for our already deployed code. The initial draft was to do this for both the Android app and the WIO terminal side of the code. However, after some brief research, it seemed that the task of writing tests for the WIO terminal had not been done before. Therefore, we decided to discard this as we would have to write our own library to be capable of implementing tests. That is why we decide to only do the Android side of testing. Although there was a decent learning curve to understand how to apply tests for the GUI side of the app; we were successful with implementing some basic testing by the end of the sprint. We have also planned to keep on expanding the tests for the next sprint. 

- **Pipeline:** The pipeline was a challenge to set up because we had not had any previous knowledge of continuous integration. However, with the help of the GitLab pipeline documentation we were able to successfully set it up. We decide to host our own runners locally since it allowed us to customize it completely to our needs. Even though we were able to set up the pipeline; it continues to be a hassle with the espresso tests not being executed. Therefore, we will be required to keep working on it for the next sprint.

## Learning outcomes

1. **Implementing Continuous Integration**
   - Learning how to work with containers to set up the continuous integration runners to be able to test our code before deployment.

2. **Refined Git habits**
   - Taking our time to do everything properly generally led to fewer mistakes.

3. **Combining the different systems with GUIs**
   - Applying the functionality to fully communicate between the systems from graphical user interfaces.


## Video demo
[Sprint 2 demo](https://drive.google.com/file/d/12Da_POwyouuIdHqi-c1N9egGhs3VoLAr/view?usp=sharing)