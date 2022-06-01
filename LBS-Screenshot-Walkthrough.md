# Summary
* Take screenshot using the LBS Screenshot tool
* Pick the best balance between acceptable image quality and low file size. (ideally < 20kB)
* Crunch it with Image Optim (Lossy MInification OFF)
* Upload via Transmit to short-lived>screenshot> whatever-the-specifics-are.

***

## Good To Know
* You must use Safari for this
* Right now, it's better to let Ivan handle screenshots for materials other than simulations.

***

# Walkthrough
## **Part 1: Get the Screenshot**
_Wherein our heroes go on a magical journey to take a screenshot and use special fancy tools._

1. Open the material.
1. Using Settings, turn the labels off. The text adds clutter and gives us nothing at such a small size anyway.
1. Maximize the window and zoom to a nice size to fill the space. If you have a retina screen available, even if it's a bit smaller, it's the best option for the best image capture.
1. Click on the Shortcuts menu in the top menu bar, and choose Take LBS Screenshot.
1. Drag out the screenshot. Don't worry about the aspect ratio.
* Aim for a small amount of padding.
* Spacebar moves the selection
* Shift and Option modify the selection as well.
* Screenshot will be ⅓-½ second behind the mouse-up
* Try to take a screenshot that shows the way the simulation will load. (Don't worry about turning on all of the features, adding a bunch of loads, making it look busy.)
1. After taking the screenshot, you'll get a couple of dialogue boxes.
* Background colour - autofills with the default grey of the background slider. If you haven't changed the slider position, this is correct.
* 3D Render? This decides whether to apply dither. Dither looks better on images with shading (3D) but pretty bad on flat art like most of our simulations. You might choose 3D if you have a lot of gradients that really suck with the regular settings.
* The ok button may be a weird colour, and/or partially cut off. Just double-click your selection for each if you want.
* When you've made your election, the shortcuts Icon will probably turn solid for a moment, then return to hollow. This is your cue that it has finished.
## **Part 2: Crunch It**
_In which our heroes learn that less is more, in terms of file size._

There will be 9 image files created on the desktop. Naming convention: properName #OfColours_differenceBetweenThis&OriginalImage

Goal: Pick the version that is the smallest file size, at a quality you can live with.
1. Open, arrow through, and play spot the difference between each. Choose the best image.
* Most of the time, you'll be able to go with a pretty limited colour palette.
* Aim for 10-20 kb. It might go up to 30-40 if it's a very complex image, with lots of colours and gradients.
* If you need to go bigger than 40 kb, get Ivan to look at it.
* Most of the time, you'll probably land between 100 and 200 for the difference between the original and the ideal compression.
1. Delete the other 8 images that you're not using.
1. Open Image Optim. Drag in the image you selected and compression will start automatically.
* Turn off Lossy if on (Tools > Lossy Minification Off)
* Don't mess with the other output options - the defaults are good.
* Remove the extra info from your file name, until it's just the name of the animation. (It's very important that this remains identical to the name of the simulation on LBS, as that's how LBS finds the screenshot.) 
* E.g. caterpillar-h-grader-brakes 40_00627.png becomes caterpillar-h-grader-brakes.png
## **Part 3: Load it**
_In which our image reaches the end of its epic journey._
1. Open Transmit
1. Go to CDIG S3/lunchboxsessions/short-lived/screenshot/TOPIC/SESSION/MEDIATYPE
If the right folders do not already exist for your material, create them.
1. Drag in your image, and transmit will upload it.
1. Verify that it's showing up on LBS
1. Publish or queue the material, if appropriate.
Want to see the existing queue? Sort Materials by Published. Toggle the sort by ascending/descending arrow - queued materials and their publish on dates will show up at the top of the list if there are any.
Want to see when the last material was published? Check the What's New section.
1. If it's a new material, post on changelog (Slack) about it so that Ivan is notified.

