![PatternStudio — From 3D models to sewing patterns](assets/patternstudio.png)

<!-- patternstudio-download -->
<p align="center">
  <a href="https://github.com/dragontailory/PatternStudio/releases/download/v0.1.0-alpha.18/PatternStudio-0.1.0-alpha.18-windows-x64-setup.exe"><img src="https://img.shields.io/badge/Download_for_Windows-v0.1.0--alpha.18-243b44?style=flat&amp;labelColor=087564" width="472" alt="Download v0.1.0-alpha.18 for Windows x64"></a><br>
  <a href="https://github.com/dragontailory/PatternStudio/releases/download/v0.1.0-alpha.18/PatternStudio-0.1.0-alpha.18-windows-x64-setup.exe">Download the Windows x64 installer (.exe)</a>
</p>
<p align="center"><strong>PatternStudio is now available for Mac!</strong></p>
<p align="center">
  <a href="https://github.com/dragontailory/PatternStudio/releases/download/v0.1.0-alpha.18/PatternStudio-0.1.0-alpha.18-macos-arm64.dmg"><img src="https://img.shields.io/badge/Download_for_Mac-v0.1.0--alpha.18-243b44?style=flat&amp;labelColor=087564" width="472" alt="Download v0.1.0-alpha.18 for Mac (Apple silicon)"></a><br>
  <a href="https://github.com/dragontailory/PatternStudio/releases/download/v0.1.0-alpha.18/PatternStudio-0.1.0-alpha.18-macos-arm64.dmg">Download for Mac (.dmg) · Apple silicon, macOS 14 or later</a>
</p>
<!-- /patternstudio-download -->

<details>
<summary>Installing on Mac for the first time</summary>

1. Choose **Download for Mac** and open the **.dmg** file.
2. Drag **PatternStudio** onto the **Applications** folder in the window that opens. Wait for the copy to finish.
3. Eject the **PatternStudio** disk image in Finder.
4. Open **Finder → Applications** and double-click **PatternStudio**.

The Mac ZIP is for the in-app updater. You only need the DMG for a first install.

This alpha has no Apple Developer ID signature or notarization. If macOS can’t verify the developer and you trust the official download, go to **System Settings → Privacy & Security → Open Anyway**, then confirm. A managed Mac may restrict this option.

If macOS reports malware or damage, stop and [report the problem](https://github.com/dragontailory/PatternStudio/issues). [Apple’s first-launch guidance](https://support.apple.com/en-us/102445)

For future updates, open **Settings → Check for updates**. Choose **Download** if prompted, save your work and select **Restart to update**.

</details>

Linux is planned for beta. iPad is planned for later.

<p align="center"><a href="https://github.com/dragontailory/PatternStudio/releases">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/dragontailory/PatternStudio/issues">Bugs and feedback</a></p>

I started **PatternStudio** as a personal project. I wanted a tool that fit the way I make my own plushies, fursuits and other costumes. Now I’m sharing it to see how it works for other makers.

You can draw seams and marking lines directly on a 3D model, see how each piece flattens and try different fabrics, colours and fur lengths. You can even check which way the fur will lie before you cut into fabric.

Save several designs in one project, then compare them side by side in the **Project Library** on the start screen.

> [!IMPORTANT]
> **This is a public alpha.** Expect rough edges. Work on a copy of your project and check the fit and seam allowances before cutting fabric.

## Your first pattern

Press **Ctrl+K** on Windows or **Cmd+K** on Mac, search for **first pattern** and choose **Help: Make your first pattern** to follow the steps on screen.

Or open the menu beside **PatternStudio**, choose **Help → Help & How-To…** and select **Make your first pattern** under **Get started**.

1. **Import a model.** On the start screen, choose **Import model**. OBJ, FBX, GLB, glTF, STL, PLY, USD and 3MF open directly. Only `.blend` files need [Blender](https://www.blender.org/download/) installed.
2. **Check the shape and size.** For a single-object OBJ, choose the file units and construction. Use **Mirror one side** only if you want matching halves. Check the preview and choose **Build fabric layer**. In **Overview**, check a known measurement and resize if needed. Check the fabric against the model in **Surface**.
3. **Make the base pattern.** In **Seams**, choose **Seam → Line**. For a symmetrical body, check **Centre guide** and use **Split at centre**. Separate the arms, waist and legs. Click to add points, then press **Enter** or choose **Finish** for each seam. Choose **Calculate Pattern** to see the flat pieces.
4. **Add markings and fur direction.** Use **Seams → Marking** for spots or stripes. Close the outline or snap both ends to seams or openings. The piece stays whole. In **Pattern → Nap**, drag on the fabric to set the fur direction. Start inside a marking to give it its own direction.
5. **Make a test print.** In **Export → Paper**, choose **Poster** and your paper size. Print **single-sided at Actual Size (100%)** with **Fit to page** off. Check that the scale bar measures 50 mm, then overlap neighbouring sheets so matching crosshairs line up.

The Windows installer is unsigned, so Windows may show a publisher warning. Open the menu beside **PatternStudio** and choose **File → Settings** to check for updates and read release notes.

## Will PatternStudio be free?

**PatternStudio for Windows will be free to use.** I plan to add optional donations later for anyone who’d like to support development. You’ll have access to every feature without donating.

I’m still deciding whether to charge for the macOS and iPad versions.

**Free to use does not mean open source.** While PatternStudio for Windows will be completely free to use, I’ve decided to keep the source code private during this initial phase of development. I may reconsider open sourcing the project after its first full release, but that decision remains open.

I genuinely value community contributions. Reporting bugs, suggesting features and testing improvements are all meaningful ways to help shape PatternStudio and bring it to the next level together.

## Tell me how it went

Use [GitHub Issues](https://github.com/dragontailory/PatternStudio/issues) for bugs, ideas or anything that felt confusing. For a bug, include your PatternStudio version, Windows or macOS version, the steps you took and what you expected to happen. A screenshot helps.

Issues are public. Please only share models and screenshots you have permission to post.

## Full disclosure — AI-assisted development

PatternStudio is built entirely with the help of AI.

I have very little background in software development. I'm primarily a user with a clear vision of how I want my software to look, feel and work. Before starting this project with agentic coding, I spent considerable time researching different approaches and talking to developers about how to build a solid foundation that would deliver a fast and responsive experience across all supported platforms.

I see AI as a tool that allows me to turn my ideas and dreams into something real, within a timeframe I could never achieve on my own.

That said, I share many of the concerns people have about how AI is being used today. I dislike low-effort AI-generated content, blatant copying and the lack of care that sometimes comes with it.

I genuinely believe in taking pride in what you create, putting in the time, doing the research, testing thoroughly and continuously improving. That applies equally to creating something with the help of AI.

AI is a tool. A very powerful one. I don't believe it deserves to be demonized. What matters is how we choose to use it.

Every feature, design decision and workflow in PatternStudio is driven by my own vision, hands-on testing and feedback from real users.

I started this project because I wanted a tool like this for myself. Making money from PatternStudio has never been my primary motivation. I'm sharing it with others who might find it useful, enjoy using it and want to help shape what it becomes.

**I hope we can build something great together.**
