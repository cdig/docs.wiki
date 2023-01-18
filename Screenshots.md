This guide will help you remember all the steps involved in creating a screenshot thumbnail image for LBS materials.

# Quick Summary
* Take a screenshot using the `Take LBS Screenshot` Shortcut
* Pick the best balance between acceptable image quality and low file size — ideally < 20kB
* Crunch it with ImageOptim (Lossy compression OFF)
* Upload to `lunchboxsessions > short-lived > screenshot > [topic] > [session] > simulation > [name].png`

<br>

# Good To Know
* You must use Safari for this
* For the time being, you should do screenshots for simulations, and Ivan will handle screenshots for other material types

<br>

# Walkthrough

### Part 1: Get the Screenshot
_Wherein our heroes go on a magical journey to take a screenshot and use special fancy tools._

1. In Safari, browse to the material you'd like to screenshot.
    * You must open a material, not just an artifact preview, as the Shortcut uses the URL of the material to determine the correct file name.

1. Using the SVGA's Settings button, turn labels off.
    * The text costs a lot of bytes, and just adds clutter at such a small size.

1. Don't adjust any other settings.
    * The screenshot should resemble the way the simulation will look when you open it.
    * So, don't worry about turning on all of the features, adding a bunch of loads, making it look busy.

1. Maximize the window and zoom to a nice size to fill the space.

1. Click on the Shortcuts menu in the top menu bar, and choose `Take LBS Screenshot`.

1. Use your mouse to drag out the screenshot selection.
    * You can hold Spacebar to move the selection.
    * Aim for a small, uniform amount of padding around all sides.
    * Don't worry about the aspect ratio — the Shortcut will automatically expand the image to be the right shape.
    * Screenshot will be captured about ⅓ second after you release the mouse.
    * If you can leave the colour key out, do it. If it's placed in a way that makes it impossible to exclude while dragging out the screenshot crop, include the entire key. (Don't bisect it; all in, or all out.)

1. The Shortcut will ask you for a background color.
    * It autofills with the default grey of the background slider. If you haven't changed the slider position, this is correct.
    * If the simulation has a white background, use `ffffff`.
    * The Okay button might be grey, but it still works normally.

1. The shortcut will ask if this screenshot is a 3D render. This determines whether to apply dither.
    * For SVGAs, you usually want to say `No`.
    * Dither looks better on images with shading (3D) but bad on flat art like most of our simulations.
    * You might choose `Yes` if you have a lot of big gradients that really suck with the regular settings.
    * The Okay button might be cut off. You can just double-click your choice from the list.

### Part 2: Crunch It
_In which our heroes learn that less is more, in terms of file size._

There will be a bunch of image files created on the Desktop. Each image is a compressed version of screenshot. The compression works in part by limiting how many colors are used in the image. They're named based on the material URL from Safari, the number of colors used to generate the image, and a measurement of the quality loss (lower is better). For example, `my-svga 32_00100.png` would be the name for a simulation named `My SVGA`, compressed down to 32 colors, with a quality loss measurement of 100.

Goal: Pick the image with the smallest file size, at a quality you can live with.

1. Open a new Finder window for the Desktop (`⇧ ⌘ D`), to make it easy to flip through the images with the arrow keys.


1. Starting from the lowest quality image (32 colors), flip through the images in pairs, and play spot-the-difference between each.
    * So first, rapidly flip between 32 colors and 40 colors, to decide if 32 colors is enough.
    * If you can't see any difference, then that probably means 32 colors is good enough and you can stop there.
    * If you do see a difference, and the difference makes the 32-color image look bad, then 32 colors isn't good enough. Continue to the next pair (40 and 48).

1. The first image you encounter that doesn't look noticeably worse than the one after it is your leading candidate.
    * Remember that these images will be shrunk down to about half their current size, so there's a pretty high tolerance for "noticeably worse".
    * Most of the time, the image should have a pretty small color count — 32 to 64 is very common for simulations.
    * Most of the time, the image should be pretty small. Under 20 Kb is desirable, but up to 40 Kb is acceptable.
      * If you need to go with more than 40 Kb to get something not-bad, let Ivan know.
    * Based on the above, you might decide to pick an image that's slightly higher or lower quality than the leading candidate. This is fine — use your best judgement.
    * Most of the time, this image should have a quality loss measurement between 100 and 200.
      * The point of the numbers is to help Ivan learn what range of quality loss "feels" good to us. This might be used to help automate image compression in the future. So if you notice you're frequently picking images above 200 or below 100, tell Ivan so he can adjust his awareness. Beyond that, the quality loss number doesn't matter.

1. Rename the image you picked.
    * Remove the extra info from the file name, until it's just the name of the animation.
    * Eg: `caterpillar-h-grader-brakes 64_00127.png` becomes `caterpillar-h-grader-brakes.png`
    * It's important that the name matches the material's URL in LBS, as that's how LBS finds the screenshot.

1. Open ImageOptim, make sure Lossy is off (`Tools > Lossy minification` should be unchecked), and then drag in the image.

### Part 3: Load it
_In which our image reaches the end of its epic journey._

1. Open Transmit

1. Open the `CDIG S3` account.

1. Browse to `lunchboxsessions > short-lived > screenshot > [topic] > [session] > simulation`
    * If any of these folders do not already exist for your material, create them.

1. Drag in your image, and Transmit will upload it.

1. Verify that it's showing up on LBS.
    * If this is a new screenshot, it should appear immediately on your next reload.
    * If this is replacing an existing screenshot, it will appear within the next 10 minutes. You might need to clear your browser cache. (Unlike some other images, this does NOT get a versioned name. You must stick to the exact name of the slug or it will break.)

1. Schedule the material for publishing, or publish immediately, if appropriate.
    * For materials that will live in the public-facing part of LBS, try to spread out when they are published so that they're typically about 1 week apart.
    * To see if there are any other materials currently scheduled for publishing, open [Admin > Content > Materials](https://www.lunchboxsessions.com/admin/content/materials), and click the Published column once to sort the table by that field. If there are any materials scheduled to be published, they will appear at the top of the list, and their scheduled date will show up under the Published column.
    * To see which materials have been recently published, check the [What's New](https://www.lunchboxsessions.com/recently-updated) page.

1. Finally, post on the #changelog channel in Slack that you've just shipped this material. Something like:
    * `New material: `
    * `Updated material: `
    * Include a link to the material after the colon.
    * If the material needs anything (eg: someone to help publish it, someone to review it before it goes live, someone to do something special for the screenshot, anything else), please include that info in the post and tag any needed people by name.