# ![Angular 2 Style Guide](https://raw.githubusercontent.com/mgechev/angular2-style-guide/master/assets/logo.png) WebStorm Live Templates Guide

[![Angular 2 Style Guide](https://mgechev.github.io/angular2-style-guide/images/badge.svg)](https://github.com/mgechev/angular2-style-guide)
[![Join the chat at https://gitter.im/mgechev/angular2-style-guide](https://badges.gitter.im/mgechev/angular2-style-guide.svg)](https://gitter.im/mgechev/angular2-style-guide?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)


#### Installing the templates
- Clone repo or download [Angular2-StyleGuide-LiveTemplates.xml](https://github.com/d3viant0ne/angular2-webstorm-templates/blob/master/angular2-templates-xml/Angular2-StyleGuide-LiveTemplates.xml) individual templates are also [available here](https://github.com/d3viant0ne/angular2-webstorm-templates/tree/master/angular2-templates-xml/individual)
- Place the XML file in your [templates folder](https://www.jetbrains.com/webstorm/help/project-and-ide-settings.html): On OSX that would be ~/Library/Preferences/WebStorm{Version}/templates
- Restart WebStorm


#### Customizing & Extending templates
Until the templates stabilize, I would expect changes based on either Angular2/TypeScript the StyleGuide or user feedback on how they flow.

**When using the main Angular2-StyleGuide-LiveTemplates.xml** 

I am leaving a section at the bottom of the XML file for users to add their own Templates.

![User Custom XML Comment](https://github.com/d3viant0ne/angular2-webstorm-templates/blob/master/assets/user-custom.png)

Adding your extensions / customizations in this section will simplify updates from ~HEAD

**Note** - WebStorm/IntelliJ will reformat the XML file as soon as you edit a template & save.

I would highly suggest you commit customizations to a fork of this repo and copy the file into your templates folder. It will make picking up changes from ~HEAD much less painful.

#### Contributing
- Issues & Pull requests for any problems in usability/flow or deviations from the [StyleGuide](https://github.com/mgechev/angular2-style-guide) are always appreciated.
- Please keep in mind these templates are based off what is defined in the StyleGuide, this is not the place to debate those style guidelines. [This is the place for any discussion](https://github.com/mgechev/angular2-style-guide)
- Remember a change to a Template / Snippet has to be coordinated across three different repositories. I will merge appropriate PR's when I can coordinate the changes across all of the repos to maintain consistency. 

> Lastly, I hope these templates are helpful. If you have any questions or problems, open up an [issue](https://github.com/d3viant0ne/angular2-webstorm-templates/issues)