---
"title": Guide to  recent breaking Readme API changes
---

I just finished upgrading one of my documentation projects to Readme's newest platform version (the one that moves you from MD to MDX and changes how GitHub syncing works). The upgrade was mandatory, and before I embarked on it, I had several pressing concerns<sup>1</sup> that I've since cleared up through sandbox tests in advance of the migration. Since I didn't find the answers when I was skimming Readme's docs, I'll note these advanced Q&As here in case they help documentarians -- or anyone else who's suddenly found themselves owning a Readme migration:

- **Question**:  I'm worried about obscure and difficult-to-troubleshoot syntax errors when I move from a lax markup (MD) to a strict markup (MDX). In my experience, MDX has lousy error messages. Will this be a terrible PITA requiring line-by-line editing?
  - **Answer:** I found that LLMs were really helpful for resolving unclear syntax error messages. My most successful strategy was to provide Claude with a complete MD topic as context and prompt, `Which lines in this topic contain MDX syntax errors? Provide reasoning, evidence, and line numbers`.  Asking for "reasoning" and "evidence" seemed to greatly improve the results. Of course, it wasn't perfect -- as a sanity test, I asked the LLM if an MD topic contained any curly braces that weren't properly contained in code fences. The LLM replied no -- even though I was staring at the offending curly brace in question! 

- **Question**: What's the deal with GitHub branching and bidirectional syncing? Do I have to rename my `main` branch in GitHub to a semantic version?
  - **Answer:** I believe that Readme expects you to ignore the GitHub `main` branch, and instead treat a versioned branch as your permanently open, published branch, e.g., `v1.0`. That seems to be working for me at present, but what that meant is that I was constantly ignoring prompts from GitHub to create pull requests from my versioned branch into `main`, until I changed my default branch in my repo settings. My main branch is simply empty at this point; renaming it or adding content to it seems to immediately break the sync.
 
- **Question**: Will the conversion from MD to MDX strip any of my markup tags?
  - **Answer:** I've noticed all my formatting tags are respected, whew!  In particular, I noticed that the conversion preserved my `<br/>` tags in tables, for example -- hugely important for some of my reference topic formatting, and not a given for MD to MDX conversions.
- **Question:** Can I sync my openapi YAML spec, or is this a one-time import? Maintaining an API reference in MDX would be a deal-breaking inefficiency! 
  - **Answer:** Yes, I can sync it with Readme's bidirectional sync feature, contrary to my initial impression! If I import my spec file to the webapp, I get a chance to disable webapp modifications. After that, Readme persists a copy of my spec in the source GitHub file directory; I just point my URL in the webapp to that new instance, and the spec is synced.<sup>2</sup>
- **Question:** I see Readme's latest CLI demands a different file structure than I currently use. Must I manually restructure static file directories and reauthor their metadata frontmatter? That would be a PITA!<sup>3</sup> 
  - **Answer:** If I use bidirectional sync and avoid the CLI, then no, I don't have to restructure my files. Readme automatically upgrades me and populates the webapp with my new MDX-compliant topics; I point the webapp admin site at a target empty GitHub repo, and it syncs the files to that repo in the desired file format and directory structure. Yay! I can effectively abandon my old MD files; I don't have to convert them by hand.


- **Question:** Is GitHub actually syncing? Can I force a sync? Why aren't my changes showing up?
  - **Answer:** Bidirectional syncing is a lot slower than my previous integration, on the order of minutes. I haven't yet found a way to manually kick off a sync, but I notice the flow is much faster from the webapp to GitHub than from GitHub to the webapp. I also notice that a webapp page edit won't sync to GitHub until I both save AND navigate away from the page (at least if I'm syncing to my published branch). I wish I could see sync status through a GitHub action, but alas, that's not the case.


- **Question:** Will my changelogs sync?
  - **Answer:** Nope. They don't show up in GitHub; I still have to create them in the webapp.

**Footnotes**

1.  The biggest was that the mandatory upgrade broke my existing third-party GitHub [integration](https://github.com/flowcommerce/readme-sync), which relied on an older version of the Readme API. I chose it at a time when Readme's own GitHub integration was much less powerful than it now is. I will move heaven and earth to achieve static site generation rather than submit to the inefficiencies inherent in authoring docs in a webapp! Even if it meant choosing a third-party open source tool that's now archived, it was still worth it.

2. You can't use bidirectional sync and the CLI together; they're separate tools requiring different static file directory structures. The structure required by the bidirectional sync appears more elegant and maintainable to me.

3. It _does_ appear that through the web app, someone can make minor edits to the MDX in a special section of each reference page that doesn't show up in the spec source. Readme combines those MDX edits plus your spec file to publish the API reference. I'm guessing this afforance is for contributors who want to add general info through the Readme web UI, but don't want to get into the weeds of API reference editing. I'll probably migrate any such contributions out of the MDX and into my spec just to keep things centralized.
