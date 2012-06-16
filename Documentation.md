
This app creates quicktimes inside of Nuke. It is meant to be more of a sample app than a 
production ready app, and we encourage you to fork it in order to adjust it to suit your needs!

This app does not have a user interface, but is instead meant to be called from inside other
apps, typically the Nuke publish app. It will generate quicktimes with slates and burnins, all
inside Nuke, and uses the following example format:

<center>
![Main Menu](images/quicktime_slate.png) 
</center>

<center>
![Main Menu](images/quicktime_burnin.png) 
</center>

# Setting up this App

Since the app does not have a user interface, you can only access it from the Tank API.
You would typically do something like this:

```python
import tank
curr_engine = tank.platform.current_engine()
app = curr_engine.apps["tk-nuke-makequicktime"]

# ensure everything is reset
app.reset()

# tell quicktime app where to read the frames from
app.set_up_input("/path/to/input/frames.#.exr")

# add one or more outputs. Each output has a profile which 
# needs to be defined in the config for this app
app.add_quicktime_output("half_res", "/path/to/half_res.mov")
app.add_quicktime_output("full_res", "/path/to/full_res.mov")

# and finally kick off the render - this will be a blocking call
app.render()

# get quicktime frames
first = app.get_first_frame()
last = app.get_last_frame()
```

Typically, the code is executed inside a hook inside another app, for example
as a post-publish hook. 


 