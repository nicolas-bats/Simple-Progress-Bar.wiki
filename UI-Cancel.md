User can cancel ongoing process at any time from user interface. Process VI must check periodically UI events with `Canceled.vi` to stop as soon as possible if the user asked to stop the process.

![User Cancel](https://github.com/tweeto/Simple-Progress-Bar/blob/master/Documentation/images/user-cancel-example.png)

In this example the user have to click on cancel button within 10 seconds otherwhise a message "Too late" will be displayed in the progress bar user interface.