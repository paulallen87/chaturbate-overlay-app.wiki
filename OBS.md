# Setup
* Download and install [Open Broadcaster Software](https://obsproject.com/download)

# Configuring

### Step 1 - Adding Chaturbate Views To OBS

Open OBS and under **Sources** click the **+** button.

![obs new browser source](images/obs-new-browser-source.png)

Select **Browser Source** and in the new popup window give your source a name. Then click **OK**.

![](images/obs-browser-source.png)

* Set the **URL** to the view that you selected
* Set **Width** and **Height** to dimentions that will match your webcam resolution.
* Click **OK**

If you want this view to be fullscreen (recommended), then resize it to fill the entire area.

### Step 2 - Adding Your Webcam to OBS

Now that OBS is displaying your view(s) you can add your webcam under it/them.

Under **Sources** click the **+** button.

![obs new webcam source](images/obs-new-webcam-source.png)

Select **Video Capture Device** and in the new popup window give your source a name. Then click **OK**.

![obs webcam source](images/obs-webcam-source.png)

Your webcam device should be selected by default.

Feel free to change **Resolution/FPS Type** to **Custom** and set the **Resolution** to something that will work nicely with your view. If the view you selected is fullscreen, then this **Resolution** should match it.

### Step 3 - Resize and Reorder Sources

Assuming that you want both the view and webcam to fill the screen, resize both of them to completely fill the area.

![obs complete](images/obs-complete.png)

If the webcam source is covering the view source, then go to the **Sources** box and drag the **Browser Source** to be above the **Video Capture Source**.

Now you should be able to broadcast both your view and webcam to Chaturbate.

# Next Steps

* [Setting up OBS with Chaturbate](https://support.chaturbate.com/customer/en/portal/articles/2820593-how-do-i-set-up-obs-)