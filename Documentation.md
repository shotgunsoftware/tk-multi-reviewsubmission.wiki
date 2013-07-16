This app creates quicktimes from image sequences and submits them as Versions to Shotgun in order to facilitate review. The generated quicktimes will have slates and burnins. Things such as font, logo position, movie compression options and burnin / slate information are currently hard coded and as such you are encouraged to fork the app and adjust to your tastes.

Here are a the current default formats for slate and burnin:

<center>
![Main Menu](images/quicktime_slate.png) 
</center>

<center>
![Main Menu](images/quicktime_burnin.png) 
</center>

This app does not have a user interface, but is instead meant to be called from inside other
apps like the multi-publish app. 

## How do I use this App?

Should you want to leverage this app from within your own apps or hooks here is a 
quick rundown of the simple way to go about it.

- Get the `tk-multi-reviewsubmission` app from the current engine. This can be done
  from inside a hook using the call `self.parent.engine.apps.get('tk-multi-reviewsubmission')`.
- If the app is available, call the `render_and_submit()` method.

Here's an example of what this can look like inside your hook code:

```python
review_submission_app = self.parent.engine.apps.get("tk-multi-reviewsubmission")
if review_submission_app:
    review_submission_app.render_and_submit(
        template,
        fields,
        first_frame,
        last_frame,
        sg_publishes,
        sg_task,
        description
    )
```

The arguments that you need to pass to `render_and_submit` are as follows:

* `template`: A template that defines where the files to publish are located
* `fields`: Fields that will be used to fill out the template
* `first_frame`: The first frame of the image sequence to process
* `last_frame`: The last frame of the image sequence to process
* `sg_publishes`: A list of Shotgun Published File objects to link the version to.
* `sg_task`: A Shotgun Task link dictionary to link the version to.
* `description`: Text to add to the Version's description.