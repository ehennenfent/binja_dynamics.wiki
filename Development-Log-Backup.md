== [https://www.youtube.com/watch?v=Fhueay95gFU Demo Video] (6/9) ==
* [https://pastebin.com/QPLFLtiQ code for the overflow binary]
* Please don't share this video outside of NCC Group until the project is ready for final release. Should be sometime in August. 
* If anyone knows of a way to get around lldb's lack of a follow-fork-mode, I'd be eager to hear it (That's why the shell doesn't spawn within lldb itself, hence demonstrating that the exploit worked in a different terminal)

== Progress Updates ==
6/23: I somehow forgot to do all but the most cursory of updates until around 16:59 yesterday, so I'll start off today by making note of all that. I started off by adding documentation to most of the code that I've written. Much of it is inadequate because I wrote it as an after-the-fact explanation of how everything works, not a real-time log of all the lines that can cause bugs and how they were fixed. It might be up to snuff for your average open source project, but it could still stand some improvement if this project is going to be targeted at beginners who might need to consult the code to understand everything. And of course, that's only the documentation within the code itself - a set of comprehensive README.md's is still in the works.

Most of the rest of the day was spent implementing the voltron improvements planned on 6/21. I removed as much of my code from binjatron as possible, and restructured the whole thing so that the only modifications to binjatron are a couple of extensibility functions that allow my plugin to patch in a bunch more code without needing to modify binjatron itself. Admittedly, the extensibility modifications were almost as long as the original code, but hopefully I can get away with that since they're more general-purpose. I also improved the handling of voltron closures, then wrapped the whole thing up in a pull request and submitted it. I know bundling different features into one PR is frowned upon (to say the least), but hopefully I've curried enough favor with snare that he won't mind. If not, we'll have to figure something else out, because maintaining an independent fork of binjatron sounds unsustainable at best.

Today, I think I'll work on finishing up some litany stuff, documentation (readme's), and testing how we handle code execution on the stack.

6/22: More of a long-term maintenance day than anything. Submitted [https://github.com/snare/binjatron/pull/12 a PR] that merges some of my changes back into the original Binjatron repo. If that gets merged, I shouldn't need to touch snare's code myself anymore. Also added a bunch of documentation to things that needed documenting.

6/21: Now that the terminal viewer exists, it's going to need a bunch more features:
* Autoscroll with new input ✔️
* Different encodings for input (raw bytes, hex, b64, python, <s>bash command</s>) ✔️
* Command history ✔️
* Bring-to-front when waiting for input ✔️
* Make default debugger gdb ✔️
Once those are done, I can work on finishing off the list from yesterday. In the future, I should work  on making the voltron implementation more modular and making binjatron more robust
* Make it easy to switch between gdb and lldb
* Make Binjatron handle temporary closures of Voltron more effectively ✔️
* Break custom binjatron commands into a separate module in order to reduce the number of functions that need to be merged into snare/binjatron ✔️

Dropping shells doesn't work tremendously well in the pseudoterminal. I got it to work by starting a screen session on the pseudoterminal as well, but I'm not really sure what was going on there. Anyway, it's clearly possible, just a question of how easy it's going to be to get the desired behavior. What's more concerning is that gdb tries to insert breakpoints into child processes immediately after a fork, and aborts if the new process (say, bash) doesn't have code at the address of the breakpoint it's trying to set. That seems like a dumb thing to not be able to disable, but I can't seem to find anything online about it. Hopefully I know someone who has seen this before and knows how to get around it.

6/20: I'm not sure what's going on with the stripped binary segfault in lldb, so I'm going to take the cowardly option and focus on other things on the issues list before I tackle that. 
On the agenda for today:
* Add highlight-on-change for flags ✔️
* Fix issues GDB has with reading from stdin ✔️
* ''Start'' adding proper documentation ✔️
* Migrate code on Gitlab to a private GitHub repo ✔️

As it turns out, the GDB issue was a bit more substantial than initially anticipated. Basically, commands issues by the voltron server don't have the same tty as the gdb process, so it refuses to read from the correct terminal. My solution for this was to write a barebones terminal emulator in python and tell gdb to connect the process to that tty instead. It's not as simple as just using the gdb window, but it was the only thing I could get to work. Even if you force gdb to use the pseudoterminal it currently lives in, the call to read either only takes one character or requires you to paste your input in. That's maybe not the worst problem from a usability standpoint, but it's sufficiently bad UX that I'd rather avoid it. Now, the other issue is that this won't work at all for lldb, so I'll have to implement a switch that toggles the terminal window depending on which debugger is in use. However, that's for another day.

6/19: Back from a week's vacation. Been working on an install script. So far, it appears that even though everything works fine on Ubuntu server edition (via X forwarding) several things break on the Desktop version. So far, I've identified that the icons don't show up properly, and that voltron has trouble syncing when first run. Edit: They updated the way plugins are initialized. That's why icons weren't showing up - the file paths were no longer correct.

Added highlight-on-change to the memory viewer, and altered the way new memory is written into the viewer so that we don't get little bits of duplicated memory showing up at the end every time we shed a stack frame.

Was reading about DWARF information, which prompted me to try out the tools with a stripped binary. It did ''not'' go well... Turns out Voltron really doesn't like trying to get the backtrace from a stripped binary, even though lldb itself has no problem with it. I'm not really sure if there's a way to fix this without submitting a PR to Voltron. Unfortunately, a lot of CTF binaries are stripped, so this is going to be kind of a necessity if we want the tools to be widely useful. Even more unfortunately, it looks like I wont be able to work around this by catching the exception or manually figuring out the backtrace from memory, since the bug in Voltron(?) ''literally makes lldb segfault''. However, it's not one of those nice simple bugs that causes a segfault ''every time''. If I've already run the binary from within lldb once, then left it open, it doesn't break when I run it from binja/voltron. Likewise, it doesn't break from the voltron cli, despite using the exact same commands as I'm using...

6/9: Submitted [https://github.com/snare/binjatron/pull/11 a pull request] to binjatron that fixes the oldest issue in the repo. It was actually just a few simple lines. Ideally, I'd like to get all the binjatron extensions I've added (not the gui features, just the binjatron modifications that allow them to work) merged into the original repo, since maintaining as few of the binjatron features myself sounds like it would be a good plan for the long-term survival of this project.  Update: PR merged. That's one step in the right direction. 

Added hyperlinking to the traceback viewer so you can now click on addresses and be taken right to that place in the binary (if it exists)

Added some truly nasty threading stuff so that if retrieving the program state fails (usually because it's just made a syscall and is living in kernel-land) we can get a callback from binjatron to update the registers and memory as soon as syncing starts to succeed again. I'm not sure if anyone has ever had a use for `execute_on_main_thread` before, but I'm glad it's in the API. Also changed the way repainting the memory window works a bit, because apparently it was getting repainted 8(!) times per update. That has shaved a lot of time off the process. Not the full redesign I was planning on, but still worlds better. I should nonetheless probably think about making the update process as efficient as possible so scrolling will be nice and quick. Admittedly, it's possible the current efficiency is fine, since X11 forwarding is probably introducing a bunch of the lag, and even that isn't nearly enough to make it unusable. 

Added the bss section to the viewer. It seems to work, but I can't be too sure since the binary I've been using to test doesn't seem to utilize the bss section all that much. Update: it works

6/8: Fixed some of the highlighting issues and locked rows to even multiples of 32 bytes, so the addresses will stay somewhat consistent even if the stack grows by a weird number of bytes. 

Added a traceback viewer that parses the current return address from memory to make it easier for rookies to spot. Hopefully that will minimize the amount of time it takes anyone who doesn't understand what "little-endian" means to figure out where the return address is stored in memory. Added a tab to the register viewer that uses Voltron's handy dereference feature to display what each register is pointing at. 

It may be possible to add individual variable annotation as well. It'll make the color blending problem [https://en.wikipedia.org/wiki/Four_color_theorem 4]x more obnoxious, but it would be cool if you could see exactly how big a buffer was in memory, and watch as the bytes you provide the program overflow the buffer. Might need to rely on Binja's type annotation, which is probably going to be in dev for a while. That said, we're already at the point where the interface does everything microcorruption does, albeit sluggishly. Assuming I can write some more performance into the memory viewer, it could be fair to say that this is close to being in a state where it'd be worth showing to people.

Todo: Add hyperlinking of addresses to relevant places (traceback, parsed return address, registers?); sync up highlighting between stack viewer and values displayed in other windows.

6/7: There are a lot of things about the memory viewer that are less than ideal. First of off, it repaints all the data <s>after every instruction</s>, which is pretty wasteful. It'd likely be unsustainable for programs that store large amounts of data on the stack. A rewrite could not only make this more efficient, but also make it easier to display changes. <s>Second, when the stack pointer updates, it shifts the data to keep the stack pointer at the first index. This makes things very confusing, but it also wouldn't make sense to fetch the entire stack segment, since we'd just be showing a bunch of uninitialized memory most of the time. Perhaps the solution is to pick a modulus and then only fetch new memory in increments of RowSize.</s> <s>Third, the lack of a consistent addressing scheme makes it really difficult to consistently remove the correct highlights. I think I might need to extend selections and rebuild everything using named selections for each register.</s> <s>Fourth, since the stack is little endian, the values display backwards. This is exactly what one would expect, but it could confuse beginners a lot. Maybe I should have another window that displays the current traceback (including stack frame number) and return address (as properly formatted hex)?</s> Fifth, I'll need to implement some sort of color mixing to get overlapping highlights to work properly once I add in highlighting for taint analysis. However, color mixing will mean that I can't just have a color glossary to indicate which highlighted value is which, which means I might need to add in tooltips as well so beginners can keep track of everything. 

Been looking into how taint analysis is going to work. Seems like I'll have to use MLIL to find all the calls to read and figure out what the parameters are, then hook each of those in manticore and mark all the bytes they touch as tainted. Then I'll have to do the same with any command line arguments, file input, etc.... Not to mention that scanf will break this. Angr at least supports scanf, but it also doesn't really have any taint analysis tools. I'll then need to build a table of all the tainted memory addresses everywhere in the program state, cache it, and display that in real time within the memory viewer. Unfortunately, that introduces a whole heap of problems. First off, I don't really know how to structure that table, since path enumeration isn't going to execute the program the same way lldb/gdb would. Update: a friend from ToB has suggested I take a look at [https://github.com/trailofbits/manticore/blob/master/scripts/verify.py this example script] that syncs up gdb and manticore. If I can get something like that to work with the taint analysis features, I should, in theory, be able to get this to work in a fairly intuitive way. 

6/6: Polished the memory viewer a bit. Now displays the correct addresses, only shows the portion of the stack that's currently being used, and has rudimentary support for highlighting blocks of memory. Fixed the single instruction lag, which was resulting from two incorrectly ordered function calls I had forgotten about.

We've got our commercial license! However, I spent the whole afternoon learning how to use Litany. 

6/5: Extremely basic hex editor is working, although things are still very clunky. Updating memory from the stack has the same problem I ran into with the registers, where the memory values displayed lag one instruction behind the ones displayed in voltron. I won't have time to fix that until tomorrow. Lots of things are rough around the edges (like the stack growing in the wrong direction), but at least it's working.

6/2: Made register window initialization a bit nicer, should be down to one click now and check for running voltron daemons so we don't get nasty crashes. Looked into adding an option to switch between lldb and gdb, but gdb support requires recompiling with Python2. I hate having this problem...

gdb has been recompiled and now mostly works. The read syscall, however, breaks it. I may leave this on the table for a while and instead focus on getting the flag display working, and perhaps taking advantage of voltron's dereference feature to add some extra context to the register viewer.

Upon doing a little digging, it seems that both Binja and other projects on github use the QAbstractScrollArea to implement the hex editor. 

6/1: Finished the frontend for register display, although it's still rough around the edges. Trying to get voltron to spit out the registers now. Having issues getting voltron to start on some binaries... 

Voltron only seems to work on 64 bit binaries right now, but that's an issue for another day. Retrieving register values works satisfactorily, and the gui highlights changes. The highlighting is kinda hacky, so I'm not looking forward to redoing it all if/when I incorporate taint analysis...

For tomorrow: Consolidate commands so rather than clicking on seventeen different toolbar buttons, the user can just click "Enable Dynamics" or something like that.

5/31: Spent most of the morning trying to get voltron notification callbacks working again. Turns out, the folks on the slack think it's most likely a bug in Binary Ninja itself. Filed an [https://github.com/Vector35/binaryninja-api/issues/705 issue], hopefully it will be a simple fix. Unfortunately, no one from Vector35 seems to have logged in today, so it's possible that will be stalled until tomorrow.

V35 eventually fixed the bug; spent much of the afternoon working on a gui to display register values. Needs type conversions set up, and all the UI plugins need some debugging done to figure out why not all of them can exist on their own. ie: register window closes instantly unless some of the *other* plugins are running?!?

5/30: [https://github.com/ehennenfent/binja_toolbar binja_toolbar] plugin now works out of the box. Will be using this for the debugger controls.
Currently there are about a thousand different ways to architect the dynamic analysis tools, and I'm not sure what the best way to move forward is. Put slightly differently, there are a million different dynamic analysis tools, all of which are designed for different things, and no single tool has exactly the featureset I'm looking for.
* [http://shell-storm.org/blog/Triton-under-the-hood/ Triton] has some cool taint analysis tools
* [https://python-ptrace.readthedocs.io/en/latest/index.html python-ptrace] would let me write a simple debugger from scratch
* [https://github.com/hugsy/gef gef] has a really powerful debugger, but writing a plugin for it might be reinventing the wheel
* [https://github.com/snare/binjatron binjatron] does a bunch of this stuff already but I'd probably have to fork and modify it rather than being able to import it directly, which is less than ideal.
* angr and manticore can probably do a bunch of these things too, but they're not designed to be used strictly as debuggers.
Rather than make actual decisions, I've pushed a plugin to allow binja to open terminal windows with a given command. Only 40 lines. Going to experiment with incorporating this into a binjatron fork.

Incorporating binjatron into the toolbar has actually gone fairly well so far. There are some weird issues where lldb doesn't want to print out the stdout from the binary when voltron is running sometimes, but I'll look into that tomorrow. It's possible snare knows something about it. A good feature to add would be to force the xterm window to the front whenever the binary is waiting for input. Seems like it would probably be fairly hard to find a consistent way to do it though. 

5/25: Got BinjaDock and binjatron to work over X forwarding. Needs to be a lot more It-Just-Works™

== Known Issues ==
* lldb doesn't always print out the stdout from the binary when Voltron is running.
* <s>Binjatron doesn't properly highlight breakpoints when they're on the very first instruction of a function</s> (Fixed)
* <s>Binjatron doesn't properly clear highlights on `call` instructions</s> (Fixed)
* <s>The 32 bit binary doesn't run. Might not be a problem, but needs further analysis.</s> (Didn't have i386 installed)
* <s>Weird behavior where some windows only stay open if certain plugins are imported.</s> (Magically vanished)
* <s>Reading from stdin doesn't work in gdb.</s> (Fixed via pseudoterminal)
* The Binja window doesn't jump to the current instruction. This is easy to implement, but I can't decide if I want it.
* <s>Message boxes don't behave anywhere near like they're supposed to. Calling sleep from the plugin ui thread makes everything turn grey</s> (Message boxes were useless anyway)
* <s>The flags don't get highlighted when they change.</s> (Fixed)
* <s>Memory values displayed in the stack viewer lag one instruction behind the actual values in lldb</s> (Fixed)
* <s>Changes to the stack pointer break highlighting</s> (Fixed)
* <s>Several features in the hex viewer repaint much more often than they need to. Going to eventually need a substantial redesign. </s> (Still not perfect, but greatly improved)
* Stripped binaries cause LLDB to segfault when retrieving information from Voltron, but only using ''my'' client implementation.
* GDB tracebacks from stripped binaries don't format correctly

== Milestones ==
* PoC plugin integration (Binjatron, Symbolic execution, Syscall annotation) ✔️ (Plugins work)
* Dockable windows ✔️ (Docking works, though I'm not using it)
* Add Voltron controls to Binja GUI ✔️
* Retrieve registers and stack frames from Voltron ✔️
* Display stack frames and register state cleanly in interface ✔️
* Highlight relevant features of stack frames (individual variables, return address, etc) ✔️ (See [[Binary Ninja Training Tools#Visualization|Visualization]])
* Rudimentary taint analysis visualization (from user input) (On hold until new manticore features are released)
* <s>Expand function call annotation from plugin</s> (Unnecessary once MLIL gets released)
* Install script that works out of the box on a fresh Ubuntu VM ✔️ (Working now, will need to keep this up-to-date)
* Extensive documentation '''IN PROGRESS'''
* [https://github.com/lunixbochs/microlathe MicroLathe] integration (Stretch goal)
* Visualize symbolic analysis tools in memory dump (Stretch goal)
* Tutorial binaries & writeup (Stretch goal)

== Visualization ==
=== Implemented ===
* Highlight-on-change registers
* Highlight-on-change memory
* Base pointer highlight
* Return address highlight
* Stack pointer highlight
* Highlight-on-change for flags
=== Planned ===
* Highlight-on-taint for memory addresses
* Highlight instruction pointer IFF it's in an available memory segment
=== Out of scope ===
* Stack Variables
: * Binja doesn't make it easy to figure out where a variable lives in memory or how big it is

== Commentary on feedback ==
Musings about potential issues raised with initial proposal

=== Legal Concerns ===
Having just spent a few hours researching relevant tools for this project, I'm becoming increasingly convinced there's a way to do it without running into any legal concerns. There are a great number of plugins that use the Binary Ninja API, but exist under their own licenses. That said, I'm no lawyer. It's certainly possible that the kind of licenses an independent developer would place on a side project and the kind of licenses NCC would need to use to protect its corporate interests have some incompatibilities. I couldn't find much guidance on this on Brains, but hopefully someone in the legal department can answer that question. 

=== Long-term maintenance ===
This is the trickiest issue, by far. While Binary Ninja does have a stable API, any project will eventually fall prey to code rot if not actively kept up to date. Keeping up this project won't be as simple as maintaining microcorruption, which, by my best guess, just sits on a server somewhere and almost never needs to be updated. Admittedly, I have a vested interest in seeing this project last for a while, since I run a security club with lots of students who struggle to learn about reverse engineering. NCC of course benefits as well from having public tools being used by the next generation of security students. However, the long term effort required to maintain those tools could be prohibitive if the community doesn't eventually pick up the slack. Given the percentage of open source projects that never get beyond one or two contributors, that's probably not something to bank on. I would tentatively say that it won't be unreasonable to get this project to a state of stability that would only ''require'' patching once or twice a year to stay useful, as opposed to once or twice a month.

=== Project Scope ===
While I think choosing a reasonable project scope will be manageable, this is complicated somewhat by the way this issue intertwines with the question of maintenance. Notably, too narrow of a scope, and the project likely won't get sufficient attention to incentivize further contributions. Too wide, and it will be difficult to have things in a releasable state by the end of the summer. There ''is'' a silver lining here though, which is that much of tools necessary to implement these proposed features already exist; it's just a matter of teaching them to talk to Binary Ninja in a way that provides a simple user experience. LLDB's python bindings would be enough to implement most of the dynamic capabilities, but it should be even easier than that - the Voltron project linked provides a wrapper around a number of different debugger platforms with a consistent API to get the state of registers and the contents of a program's memory. It even includes a Binary Ninja plugin that highlights the current instruction and breakpoints in the graph view. That certainly isn't to say that this project is going to be trivial, but there could be times when the GUI programming is the most challenging part. 

Update: 5/25 - found a plugin called [https://github.com/NOPDev/BinjaDock BinjaDock] that lets you create your own UI windows. Bless.

== Project Status ==
<!-- (Draft, Proposed, Active, Completed, etc.) -->
Active

== Project Proposal ==
=== What is being looked at?  ===
This project aims to create a series of plugins for the [https://binary.ninja/ Binary Ninja] reverse engineering platform that will make it easier for students to learn how binaries work. Notable tools could include a visual debugger and a live memory viewer. The closest analogy would be an attempt to recreate the [https://microcorruption.com/ microcorruption CTF] interface developed by Matasano, but using tools that run outside of a browser and that can operate on a wider variety of binaries. The final goal would be the establishment of an open source project that would make these tools readily available to students and allow for long term maintenance and updates.

=== Why is this cool and who will care?  ===
Reverse engineering binaries will likely continue to be a commercially marketable skill for some time. However, even with the abundance of readily available training materials, it remains a difficult skill to learn. Many students have expressed frustration with the amount of knowledge required to make even modest progress on simple binaries. 
 
Binary Ninja is a reverse engineering platform in competition with tools such as IDA Pro and Hopper. It is often marketed to students due to its relatively low cost, clean interface, and ease of use. However, it has yet to gain significant professional adoption due to a lack of a few premium features, most notably a decompiler. 

This project aims to attack the first problem by developing tools that will make it easier for students to understand what a given binary does. Binary Ninja already provides useful annotations at the level of individual instructions, but further improvements could be made by adding dynamic analysis capabilities, better visualizations, and explanations of some multi-instruction operations. A well-maintained open source project containing plugins that implement the features above and perhaps a few sample binaries could become as much of a staple for beginning hackers as microcorruption has been.

=== Who will be doing the research?  ===
[[User:Eric Hennenfent]]

=== How many person days of schedule time do you need?  ===
This would be a summer intern project, running from the approval date until August. 

=== What expenses will there be, and what is the estimated total? ===
Binary Ninja offers [https://binary.ninja/purchase/ three classes of license]. While the project will target the student version of the software, it will likely be necessary to obtain a $400 commercial license, as this license unlocks additional features that could simplify development and avoids any potential legal issues that could arise from a corporate entity like NCC purchasing a student software license.

'''Total: US $400'''

=== Will a white paper be produced?  When?  ===
An in-depth technical paper will likely be unnecessary. A fairly detailed blog post providing descriptions of the tools, instructions on how students can use them for assistance while learning about reverse engineering, and a statement of NCC's involvement of the project would likely be sufficient to provide publicity for the project, leading towards adoption by students.

=== Will a tool be produced?  When?  Please describe it.  ===
The first tools produced by this project will likely focus on providing a more visual experience for students. The interface for Microcorruption is a good example: it includes a live view of the program memory and register state, complete with highlighting. While microcorruption shows the entirety of the memory, this could likely be made even more useful for beginners by highlighting individual stack frames and the return addresses of different functions. Microcorruption also provides a live debugger, which Binary Ninja does not currently provide natively. However, an MIT-licensed [https://github.com/snare/binjatron plugin] exists to provide [https://github.com/snare/voltron Voltron] integration, and a number of Python symbolic execution tools (such as [https://github.com/angr angr] and [https://github.com/trailofbits/manticore manticore]) exist, all of which could be used to build this feature. 

=== Are advisories a likely outcome?  At what phase of the project would these emerge?  ===
No, this project does not involve vulnerability discovery, so advisories are not a goal.

=== Will a presentation be produced?  What conferences will it be submitted to?  When will it be ready to present?  ===
As the educational tools produced by this project are aimed at relatively inexperienced students, it is likely that it would not fit the audience for most major conferences. It is possible that it could be appropriate for conference events aimed at students, including, for example, [http://www.hak4kidz.com/ hak4kidz]. 

=== Additional Comments: ===
Binary Ninja is produced and maintained by [https://vector35.com/ Vector 35 LLC]. They have [https://binary.ninja/cla.pdf rather restrictive requirements] regarding contribution to their code. However, their [https://binary.ninja/faq/ FAQ] states that they welcome the development of independent plugins using their MIT-licensed API, which does not require signing over exclusive control of the code to Vector 35. It seems like there should be no issues developing an independently maintained repository of plugins that integrate tightly with the API, but someone with legal/OSS expertise may wish to look this over.

== Approvals ==
<!-- This section is for research team use; please do not edit. -->
None yet.
