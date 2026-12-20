---
title: "How to Design an Application in 2026"
date: "11-19-2026"
excerpt: "Wayyy different than before"
cover_image: "https://pub-27385dc315374040a5828a553a6b48b9.r2.dev/CleanShot%202026-12-19%20at%2010.13.09%20PM.png"
tags:
  - Swift
  - iOS
  - Design
  - Oil and Gas
---

## Background

I have to be honest: as a creative and designer, I hate [Figma](https://www.figma.com) and tools like it. I hate that so much work is poured into creating high-fidelity mockups that ultimately don't do anything. I get that the assets those tools produce end up in production and development pipelines where people have to agree on things. But as a creative and an engineer, I have always felt that these steps slow things down, and that even in big orgs they aren't really needed.

Earlier this year I started a new job as a software engineer at [Liberty Energy](https://libertyenergy.com). At first I didn't realize it, but there is so much room for creative ideas to take shape, both solo and within a bigger organization.

## Designing the Application

Let me be clear here: designing an application to fit an existing product is WAY easier than doing everything from scratch. Maybe that's why I'm in "I hate Figma" mode, since all the user interface decisions had already been made. That's something I'll have to interrogate later. To start, the company I work for has a web application, FracPulse, that hundreds of field operators, engineers, and sales staff use every day. I should know: I recently implemented usage tracking, and I can see the variety of people using the application at any given time.

The thing about this application is that it is purely web-based. It's all JavaScript all the time, and it's best used on stationary or semi-stationary hardware like desktops and laptops. I found it strange that in an industry where high mobility is a requirement, the main application used to track the health and usage of multimillion-dollar assets should be relegated to the inherent limitations of web experiences on the desktop.

That's when I had the idea to build a high-fidelity mockup of a native iPhone app. Side note: I didn't want to develop the entire application. There are team and personal priorities that take precedence in an organization as large as Liberty Energy, and my thinking was that by creating a really well-done hi-fi mockup, I could get approval to develop the entire thing.

## Tool Selection

So I have this idea, now what? I roughly know the time and money it would take to create and maintain a separate application aside from the web app I'm actually paid to work on. So the mockup has to be advanced enough to leave decision makers no choice but to approve the project. What tools do I have at my disposal to create it?

Maybe this is another reason why I'm so off Figma at this point. First, it is a web-based design tool, and for me that is already a demerit. For anything that requires significant hardware resources, why not develop a fully fledged native binary? (No, [Electron](https://www.electronjs.org) applications don't count.) Figma in a browser is a pain in the ass to use. Every other creative tool I can think of, including [TouchDesigner](https://derivative.ca), [Pixelmator](https://www.apple.com/pixelmator-pro/), [Final Cut](https://www.apple.com/final-cut-pro/), [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve), and [Blender](https://www.blender.org), has a native macOS binary that runs on device, because 1) why would internet be required? and 2) why not tap into the native APIs that let developers fully utilize the hardware the software is running on??? I know web rendering has come a long way, and I'm actually really happy that people are doing things on the web, but I cringe at the fact that my job has given me a fully maxed-out MacBook Pro and I'm stuck using a web app that isn't optimized for my device.

As I kept thinking, I thought back to my experience developing [LOTA](https://lidarota.app), my own application, and that's when I knew the design tool wouldn't be Figma or an [Adobe](https://www.adobe.com) product at all. It would be the software development environment itself, in my case [Xcode](https://developer.apple.com/xcode/).

When I was developing LOTA, I was a solo developer with limited resources. I did not have access to premium Figma features, and I sure as hell wasn't paying Adobe for the privilege of using their shitty software. All my design decisions were made using my own hardware: refreshing the live canvas over and over in Xcode, recording the screen, and projecting that recording onto a live 3D model in the browser to make marketing videos of the product. You can see those [here](https://lidarota.app).

With this in mind, I knew that for this application, Xcode would be the main design tool going forward. Concretely, that meant [SwiftUI](https://developer.apple.com/xcode/swiftui/) in Xcode 27.1, targeting iOS 27, with the SwiftUI canvas previewing every screen on an iPhone 18 Pro Max. The "design file" is the app itself.

## Process

As I alluded to earlier, the work to create this high-fidelity mockup was cut by maybe three quarters. My goal was to make the monitoring system field operators use entirely mobile-friendly, with native mobile hardware features that would make it a joy to use, but a lot of the decisions about what is actually supposed to be in the application were made long before I got hired.

The first thing I had to do was decide how to condense an application with 14 sidebar pages, 3 upcoming features, and an existing brand identity into the footprint of a mobile device. I studied the existing application carefully, following clicks and actions all the way through, finding redundancies, and trimming clicks and pages where I could. I have to mention that using Figma or tools like it at this stage would probably have been okay, but pen and paper work just as well.

Where I landed was four tabs:

- **Home:** a chat with Pulse, an AI assistant for frac completions, plus links to the rest of the website's pages.
- **Schedule:** the crew schedule as a scrollable timeline, with a toggle over to a map of where every crew is working.
- **Crews:** each crew's maintenance, equipment condition, activity, telemetry, and energy.
- **Performance:** a live card each for Fleet Performance, Energy, and Telemetry, where every card opens its full page.

The biggest cut was the website's Dashboard. It didn't make sense to cram a desktop dashboard onto a phone, so the Performance tab's live cards replace it entirely. The rest of the website's sidebar (Assets, Maintenance Scheduler, Equipment Report, FE Tracker, Pump Maintenance, Analytics, Connectivity, and Subscriptions) is still reachable from Home, so nothing is lost; it's just not taking up prime real estate. Branding carried straight over: the accent color is the FracPulse logo red (`#EE273C`), and the app follows the phone's light or dark setting, with solid black backgrounds in dark mode.

Once I had settled on an overall layout, I had to think of features that would become a unique advantage on a mobile device, or at the very least be much easier on one.

I settled on about three:

- Using on-device voice-to-text speech processing through native iOS APIs and libraries
- Leveraging the camera to perform actions like filling out forms and uploading scanned documents
- Taking advantage of the tightly integrated built-in apps like Mail, Notes, and Calendar

None of these on their own are groundbreaking features, but due to some internal work going on inside Liberty Energy, they set the stage for a new way to interact with incoming field data that feels seamless and as easy as sending a text message.

Voice and Mail made it into the mockup, and they show the idea best. You tap the mic on Home, ask Pulse "What's the DGB for the Buckeye crew?", and watch a live waveform while you talk, just like recording a voice message in Messages. Pulse answers with that crew's numbers and a "Take me there" button that jumps straight to the crew's Energy page. Then you type "This looks good. Send an email to the field engineer with the data." and Pulse drafts the email for you in the native Mail composer, with the answer as the body and the stage-by-stage data attached as a CSV. On the web, that is a dozen clicks, an export, and a trip to Outlook. Here, it's two messages.

Since I was building in Xcode anyway, I got everything else native for free too: charts are built with [Swift Charts](https://developer.apple.com/documentation/charts), the crew map uses [MapKit](https://developer.apple.com/documentation/mapkit), and any chart can be exported as a PDF, PNG, or CSV through the standard iOS share sheet.

## Results and Conclusion

Below are the results:

I make a point of saying in the video that none of Liberty Energy's backend services are hooked up, and that all data is fictitious and only there to illustrate what the application may look like. I then orchestrated a walkthrough of the application, simulating usage through pre-generated actions that I can play at the tap of a button. There is a little ▶︎ button next to Past Chats on Home that kicks off a scripted tour: about 4 to 5 minutes covering the voice question, "Take me there," the email follow-up, a flip into light mode, then Schedule, Crews, and Performance, before ending back on Home. Every control the tour "presses" does a little jiggle first so viewers can follow along, and the whole script has a single pace setting I can turn up or down to slow the tour or speed it up. I then took a screen recording of the actions playing out and projected that screen recording onto a 3D model of an iPhone within a browser environment that I made.

For a "mockup," it ended up being roughly 13,000 lines of SwiftUI across 57 files, with around 90 unit tests, built in a few weeks. That's the whole point: there is no handoff from design to development, because the mockup is already most of the way to being the real app.

I believe this is the way forward for mockups. Instead of countless diagrams and Figma-made screenshots, we show people what the application is supposed to look like at the outset.

| ![Application](https://pub-27385dc315374040a5828a553a6b48b9.r2.dev/fracpulseAppHIFIMockup_compressed_cropped%20-%2001.mp4) |
| :------------------------------------------------------------------------------------------------------------------------- |
| _Final render of the HI-FI Mockup_                                                                                         |

And what of my methods? As for creating a pseudo version of the application and using it to get permission, I would say it worked quite well. I can't advise everyone to do the same thing. If you are a quant working in a high-pressure environment, developing an almost-working version of an application maybe isn't the best use of your time. But if you are like me and work within a group of people who value creativity, innovation, and, most of all, initiative, then I would certainly give it a try.

| ![Application](https://pub-27385dc315374040a5828a553a6b48b9.r2.dev/CleanShot%202026-12-20%20at%204.26.19%20PM.png) |
| :----------------------------------------------------------------------------------------------------------------- |
| _Conversation between me and my project manager_                                                                   |
