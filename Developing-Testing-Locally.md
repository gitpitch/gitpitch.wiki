[[images/gp-banner.jpg]]

### Online Workflow

The basic online workflow when working with GitPitch is as follows:

1. Write some Markdown using your favorite text editor
2. Git-commit and push your Markdown as `PITCHME.md` to your repo
3. Open review your presentation on `gitpitch.com`
4. Iterate over steps 1. through 4. until done

### Offline Workflow

However, sometimes you may want to develop some or even most of the content for you presentation offline (locally) and then push the final `PITCHME.md` when you are done. While there is no dedicated tool for GitPitch that supports this kind of `develop-then-preview` workflow there is a simple approach that may be useful for some. This approach is outlined as follows:

1. Create a simple, single-slide presentation `PITCHME.md` and push it to your git repo
2. Open your single-slide presentation on `gitpitch.com`
3. Click `Offline` to download the self-contained presentation bundle
4. View and verify your presentation per the [Offline Wiki instructions](Slideshow-Offline)

Once you have verified that you can view your presentation offline then you can use your offline bundle as an offline presentation development environment.

Within the offline environment you can develop your presentation Markdown content by simply updating your `PITCHME.md` file. You can find that file within the offline bundle here:

```
assets/md/PITCHME.md 
```

When you update the content in this PITCHME.md file you can then reload your offline presentation in your browser and observe/preview your changes. Note, you may need to clear your browser cache before each reload depending on how your local HTTP Server works.

Then when you are satisfied with your local content and want to start sharing your presentation with a wider audience you can take your final `PITCHME.md` and push it to your git repo.

### How About Image Assets?

It's also very simple to work locally with images for your presentation. As noted above, when you work locally using the offline bundle as your development and test environment you use the following file to develop the Markdown content for your presentation.

```
assets/md/PITCHME.md 
```

If you want to use images within your presentation then simply add an `assets` directory alongside the `PITCHME.md` file and place your image files in that directory. For example:

```
assets/md/PITCHME.md 
assets/md/assets/pic.png
```

You can then use a relative URL to access that image in your `PITCHME.md` markdown file:

```
![PIC](assets/pic.png)
```

The final step you need to do is to make sure than you push this `assets` directory and it's contents when you are also pushing your `PITCHME.md` to your git repo.

