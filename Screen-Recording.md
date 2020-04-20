Here are some scripts that can be pasted into the browser console to make things look nice in a video.

```javascript
// Hide the SVGA Settings button
document.querySelector("[x-gui] > :first-child").style.display = "none";

// Hide the LBS header
document.querySelector("#header").style.display = "none";
document.body.style.paddingTop = "0";

// Make a full-size Lesson title. Note that you  might want to tweak the padding and font size based on the length of the title.
document.querySelector("#title").style.padding = "7rem 0";
document.querySelector("#title").style.fontSize = "6em";

// Nicely scroll through a lesson, activating SVGAs as we go. This will take about 10 minutes to scroll through a decently-sized lesson, letting you ramp up in post to over 2000% speed for fast scrolling and down to 100% speed when looking at a single page.
window._scroll = 0;
window._scrollSpeed = 0;
function tick(){
  window._scrollSpeed += 0.003;
  window._scrollSpeed = Math.min(1, window._scrollSpeed);
  window._scroll += window._scrollSpeed;
  window.scrollTo(0, window._scroll)
  requestAnimationFrame(tick);
};
requestAnimationFrame(tick);

// Scroll from one spot to another with nicer ease-out than above
start = window.scrollY
end = 2000
time = 3
LBSTake("Tween")(start, end, time, function(v){window.scrollTo(0,v)})
```

# Capturing the screen

We should use OBS for recording the screen for marketing videos, with the following settings. These produce a nice quality result, with minimal CPU usage while capturing, at the expense of large-ish video files.

![](http://lunchboxsessions.s3.amazonaws.com/static/github-lbs-wiki-obs/1.png)
![](http://lunchboxsessions.s3.amazonaws.com/static/github-lbs-wiki-obs/2.png)
![](http://lunchboxsessions.s3.amazonaws.com/static/github-lbs-wiki-obs/3.png)
![](http://lunchboxsessions.s3.amazonaws.com/static/github-lbs-wiki-obs/4.png)

Known issues:
* Color accuracy is a little poor, and is affected by the monitor color profile
* CPU usage is still around 10-15%, which is not ideal — it'd be good to spend MORE CPU for a higher quality result. Though it'd also be good to spend LESS CPU so our dang animations don't stutter so much. Ugh!

# Making our content look good when captured

Capture footage from Chrome, set the browser window to 1920 wide and around 1120 tall, using the size display in the top right when the dev tools are open. The extra height (above 1080) is to hide the loading bar when navigating pages. Set the browser zoom to 150%.