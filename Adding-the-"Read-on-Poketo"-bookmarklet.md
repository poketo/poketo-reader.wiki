You can use Poketo across the web through the use of a _bookmarklet_, a special kind of bookmark which runs code. The Poketo bookmarklet will, on [supported sites](https://github.com/poketo/poketo#supported-sites), open the series or chapter in the cleaner, simpler Poketo reader.

**For desktop users**, go to [the about page](https://poketo.app/about) and drag the bookmarklet link to your bookmarks bar. Done.

**For mobile users**, it's more complicated. Read on for details.

_Sorry in advance for the difficulty of this process. Mobile devices do not make it easy to add bookmarklets._

_This guide is also lacking details about Android. If you have an Android phone and can contribute screenshots and instructions, it'd be greatly appreciated!_

### Step 1: Bookmark Poketo

Head over to [poketo.app](https://poketo.app) and bookmark the page. **On iOS**, tap the share icon and then press Add Bookmark. **On Android**, …

<img src="https://user-images.githubusercontent.com/303731/48658831-dd5ccb80-ea8b-11e8-841a-61c6e7994bbd.png" alt="Adding a bookmark" width="700" />

### Step 2: Copy the bookmarklet code

Select all of the following code and copy it to your phone's clipboard.

```
javascript:(function()%7Bvar s%3Ddocument.createElement(%27script%27)%3Bs.setAttribute(%27type%27,%27text/javascript%27)%3Bs.setAttribute(%27charset%27,%27UTF-8%27)%3Bs.setAttribute(%27src%27,%27https://poketo.app/bookmarklet.js%27)%3Bdocument.documentElement.appendChild(s)%3B%7D)()
```

### Step 3: Update the bookmark

With the code copied, we'll now paste it into the bookmark we made before.

**For iOS**:

1. Tap the Bookmarks button in the toolbar.
2. Tap Edit on the bottom right. Select the Add to Poketo bookmark that you created in Step 1 to edit.
3. Tap its URL, tap the X to clear it, tap-and-hold for the magnifying glass, then tap Paste.

**For Android**:

1. ...

<img src="https://user-images.githubusercontent.com/303731/48658897-96bba100-ea8c-11e8-8159-d13f7be4ed2d.png" alt="Updating the bookmark" width="700" />


### All done!

The bookmarklet is ready to use! Try it out by going to [this series](http://merakiscans.com/senryu-girl/5) and tapping the bookmarklet. It will redirect you to read the series on Poketo.

As soon as this can be made simpler, it will be. Thanks for your patience, and thanks for using Poketo!