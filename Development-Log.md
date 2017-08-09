This is a copy of the internal development log as it appeared on August 9th, 2017. 

## Current To-Do List
* Make Explainer intelligently switch between LLIL and Lifted IL ✔️
* Make Explainer have more logical behavior on conditionals ✔️
* Add documentation regarding structure to README and inline docs in code ✔️
* Look into cleaning up instructions that map to big blocks of LLIL ✔️
* Make it easy to extend explainer with instructions that aren't directly in the LLIL ✔️
* Refactor dynamic tools to add API plugin directory ✔️
* Look into inserting code on the stack into Binary Ninja in real time ✔️ (See 07/06)
* Figure out if working syscall annotation actually exists or if I need to rebuild it (It does, but only for 32 bit) ✔️ (Added 64-bit myself)
* Actually implement better multiarch handling and multi-language handling in explainer ✔️
* Patch LLDB support back in to binja_dynamics so that the correct setup commands will be run whenever we open a new debugger ✔️
* Fix shell support in GDB ✔️*
* Add terminal redirection to LLDB (works for stdin, but not stdout. Possible related to previous issue) ✔️
* Double check that highlighting works okay when we skip over things that change the stack pointer ✔️
* Fix PR to binjatron so that behavior is consistent between GDB and LLDB ✔️
* Finish adding more documentation to binja_dynamics ✔️
* Finish plugin components for binja_explain_instruction ✔️
* Add Script to Recompile GDB ✔️
* Add binary location if it's not in the default location ✔️
* Bundle existing plugins into wrapper that manages dependencies and updates via git ✔️ (I tried. The API is bugged)
* Improve formatting in cheat sheet plugin ✔️
* Determine once-and-for-all whether it'll be possible to eliminate temporary flags/registers from the explanations ✔️
* Integrate Manticore (Mid-July, pending concrete execution features) **?**
* Refactor highlighting to support "sets", so that the user can switch between taint highlighting, stack frame highlighting, variable highlighting, etc. **ON HOLD UNTIL 1.2**

## Progress Updates
8/8: The plugin manager works reasonably well for installation on a (relatively) fresh copy of Binary Ninja. Still need to paste the snippet into the console afterward, but there's nothing I can do about that until the core bug is fixed.

I might be able to make a better return address calculator by using the API to calculate the value of the stack pointer when return is called. I'll probably still need a fallback, but it's better than nothing. It'll work like this: If we can calculate the current offset of the stack pointer from the base of the stack frame, and calculate the offset of the stack pointer at the return instruction, we take the difference between the two and highlight the section that many bytes down from the current stack pointer. If for some reason we can't calculate one or the other, we fall back to highlighting the bytes after the base pointer (I suppose? Maybe it would be better to highlight nothing at all). If there's no return in the current function, we fall back to whatever is behind the base pointer.

A slight (huge) problem has arisen due to the fact that Binary Ninja's stack pointer calculations aren't always accurate. When we align the stack to `<n>` bytes, we no longer know what the offset to the base pointer is, because we don't know by how much the stack was out of alignment before. We can try to calculate offsets via the base pointer instead, which is much less likely to change (gotta save the stack pointer somewhere) but that doesn't change that we never know whether the calculated stack pointer is correct.

My current solutions is just to use the base pointer when available, and fall back to the stack pointer when it's not. We'll see how well this works out in the long run. One thing I might consider doing is grabbing the return address from the GDB backtrace (If I can. Can I even do that?) and comparing the two to see if they're even close to matching (or, of course, if we've overwritten it).

8/7: I'm back after a week of absence. The coming few days will be in preparation for releasing the code. I don't have a strong direction in mind so far, so it'll largely be fixing things as I find them.

Added a future timeline to the blog post and worked with the package manager a bit more. It would seem I really need a clean install to test with, as I'm currently stuck in a half-broken state.

7/28: I've got an extremely simple reimplementation of the angr plugin based on Manticore now. I'm not sure how far I want to pursue this vein, since writing symbolic execution tools without a visualizer is going to teach students to blindly rely on their tools.

Worked on adding some functionality to the emilator. Even if it's not going to be finished by the end of the summer, it probably can't hurt to work on it as it'll be a necessary component of the next steps of this project.

Talked to Jason regarding release timelines. The current plan is to submit the plugins to the community repo for testing on the 10th, and announce the release via the blog post on the 14th. My last day here will be the 18th, so I should have time for bugfixes and feedback before leaving.

7/27: The latest dev branch of Binja just got some pretty powerful type propagation. I've been playing with it for the last hour or so, but unfortunately (and unsurprisingly) it looks like I'm not gonna be able to get variable highlighting working, as it's still not high-level enough to infer types and sizes without user input. Not that I'd expect it to be, and user-aided highlighting could still be useful in the long run, but it seems like it'll be needless complexity right now.

I never thought I'd say this, but a big part of me wishes that the plugin UI API was written using web technologies (and that it existed...). While I'm sure building a working hex display via CSS would be living hell, it would be a lot easier to implement something that handles multiple overlaying highlights cleanly using something that isn't powered by QPainter.

Copied from the Manticore slack: I've been trying to do something where I let the user highlight some memory and mark it as tainted. Then they can continue executing the program in GDB and watch as the taint spreads.
There are two problems with that:
The first is the initialization - I can't just set a hook at the current instruction pointer and mark the memory as tainted, because this might not be the first time the binary has visited that instruction.
However, once Manticore can load from a linux coredump, this problem goes away. I can just tell GDB to dump the current program state, and let Manticore initialize from that.
The second, trickier issue is keeping Manticore synced up with GDB.
If I hook every instruction and prevent the function from returning until it gets a signal from another process, I can make Manticore step one instruction at a time. Unfortunately, that doesn't work for stepping over function calls or continuing to the next breakpoint.
Initially I thought I could just run the entire program in Manticore, dump the tainted memory addresses after each instruction executed, then match those after the fact to the current instruction pointer in GDB.
Unfortunately, that doesn't work either, because if I tell GDB to step over a recursive function call or continue through multiple iterations of a loop, the next time Manticore encounters the instruction at the address where GDB stopped, its state will be at least one iteration behind the current GDB state.
The only way I know of communicating the entire program state out of GDB is a coredump, but I can't reinitialize Manticore's entire state, or I lose the tainted values.
I've thought about serializing the register states in GDB and Manticore, and comparing those, but that seems brittle and inefficient at best.
Incidentally, from my limited time perusing Ponce's code, it looks like the IDA debugger includes a way to get the number of instructions that have been executed since the last time it stopped. That makes it easy to synchronize the states, since Manticore can just be allowed to continue for `<n>` more instructions as well.
Unfortunately... GDB doesn't have that. There are interesting tools for recording execution traces, but I haven't found a way to just get the number of instructions.

I'm leaning towards Manticore integration being entirely separate from the other dynamic analysis tools. *Maybe* post 1.2 when I can assume a nice robust memory viewer that can be decoupled from other things, I can think about mixing the two together. It just seems like it's going to be way too difficult to sync up Manticore with GDB, because the way they work is just so different. Nothing against either of them; they just weren't designed to work together. It seems like the only way to elegantly do this is to modify an existing debugger to support taint analysis, or to modify an existing symbolic execution tool to be a debugger. Maybe adding taint tracking to Josh's LLIL emulator someday will be an option.

7/26: Submitted [a PR](https://github.com/trailofbits/manticore/pull/414) to Manticore to fix the missing taint parameters. I still don't have as much access to the initial state as I'd like, but at least now it's *possible* to set up tainting, even if I can't do it before running the binary. Perhaps that's actually okay.

Fixed argument setting with LLDB. Looked into the issue I filed on the 17th about improper lifting for `cdq`. Josh Watson has submitted a PR that I think will fix it, although it seems like it's not getting lifted at all anymore, so I'm not sure what to make of all that. At the going rate, it seems like most of Vector35 has taken the week off (thanks, Defcon) so I may need to wait for a while to find out if I can close that.

I'm not going to be able to install the explanation plugin automatically because while it's been linked as a submodule on the plugins index, it hasn't been added to the plugins.json file, or, for that matter, the readme. V35 seems to check that repo only occasionally, so I'll probably have to do all my upcoming submissions/fixes at once to maximize the chance of all of them getting noticed.

I've got some options in front of me, but none of them are great. I can set arbitrary buffers to be symbolic, which is more or less what I want. However, I can't use the contents to inform the symbolic execution. That means I can write a plugin to aid in solving for the input of a crackme fairly easily, but I can't just find the tainted memory addresses if I already have all the input to the binary. Even if I did, I still don't have a great way of synchronizing manticore with a debugger, although I suppose it wouldn't be impossible to build some sort of a trace tree that I can follow down in sequence with the debugger. It would probably take up a lot of memory, but unused ram is wasted ram I suppose.

Turns out, there's a way to use the contents of a tainted buffer to inform the symbolic execution; it was just way buried. Rather than using a byte vector, I can use a bunch of constant bit vectors, which will (as one might have guessed) always be constant, but are still smt expressions, so we can do taint tracking over them. Thanks, JP!

7/25: I've figured out how to get the manticore dev branch to hook memory reads and writes. Had to inherit the manticore class because the callbacks can't be called outside of the class (breaks a unit test that probably doesn't need to be there). I think what I'd have to do is let the user mark a selection in the memory viewer as tainted, plus add a separate window that allows users to manually specify arguments and input to the binary, that automatically pulls from previous interactions and set arguments, but allows them to be changed after the fact. Then I can run manticore with the same input as the binary, and the proper addresses tainted, and then.... I'm not sure. I still need to figure out how to treat taint analysis like a step by step debugger

Updated the dynamics documentation slightly and added screenshots to relevant places. It looks like Manticore's API is really lacking in taint support. The smtlib module supports setting taint for bit vectors, booleans, and bytes arrays (probably all I could want), but the API functions that use it don't actually have a way to set the taint. Do I need to pull from it and file a PR? It doesn't look like there's anything that would break by adding the relevant arguments, it's just that they've been forgotten.

Since it's a very simple fix, it's been suggested that I add taint argument propagation in myself, then PR manticore. It's going to take my poor VM a very long time to handle all the tests, but I suppose that's necessary.

7/24: The blog post draft is up to 900 words. Probably should be at least 600 more before it's ready to go.

[Link to blog draft](https://gist.github.com/ehennenfent/7af791c01862b7a6ca603d0bfe0222d9). I've hit 1500 words. It's made me realize that the documentation for binja_dynamics needs to be updated to clear things out of the wiki and better explain the specifics of all the features (like highlighting). Screenshots would be helpful. Speaking of screenshots, it would be helpful to include a screenshot of the explanation plugin within the overflow 1 writeup, seeing as that's the one I link in the blog post.

7/21: Videos finished rendering overnight. I've got the uploads running now. Links [here](https://youtu.be/egTjMki3GQ4), [here](https://youtu.be/8FpxS_Vb6HY), and [here](https://youtu.be/uZ0ZCmR-Z4c).

I've been reading this [taint analysis paper](https://edmcman.github.io/papers/oakland10.pdf) for the purpose of looking for inspiration as to features that might be possible to implement once the Manticore changes are pushed. I'm not sure it accomplished that goal, but it did make it abundantly clear that "rudimentary taint analysis" is far from a simple problem. There are a lot of questions about deciding whether a variable is tainted that don't have obvious answers, and they could *all* be confusing if Manticore's taint policy doesn't match what the user was expecting.

7/20: First tutorial video has been shot. Working on the last two. Both videos are gonna need some editing.

If we overwrite the stack pointer with the base pointer, then clear the base pointer, we lose the stack pointer highlighting because it gets cleared after the fact.

Final cuts are rendering. I doubt they'll all be finished today. The audio is still trash, but it's about as good as I'm going to get it. It's not like I can really be too surprised that a corporate security office doesn't have its own sound studio. I can't put the videos into the writeups until I have youtube links. Not sure if I should start drafting the final blog post, or fix the highlighting first.

Highlighting now works like it's supposed to. Finally implemented named highlighting after thinking I'd fixed all the issues months ago. Gonna wait for a while before pushing just to make sure I didn't subtly break something else.

7/19: I got GDB argument passing working. Voltron attempts to decode incoming bytes as UTF-8, which causes some severe issues with certain bytes being passed as arguments. The best way I can come up with of working around it is writing the GDB commands to a file, then telling voltron to source the file from within GDB. It's dirty, but not likely to break, as far as I know.

The writeup for overflow 2 is done. I have working exploits for both overflow 3 and overflow 4. I'm going to do overflow 5, then write them all up, or possibly make videos since there's a lot to cover? I keep finding bugs to fix as I'm doing this - for overflow 4, I had to change the way the stack is displayed so that the stack frames move, but the top never shrinks. Otherwise, old shellcode gets cut off. Not sure how I didn't run into that with other binaries.

Working exploits for all five binaries. Turns out I've almost entirely forgotten how to do ret2libc, so it took longer than it should have. The lack of any ability to sync things between views has gotten annoying, since I'd really like to be able to follow the instruction pointer wherever it goes. IE: if we're executing code on the stack, I want a live disassembly that will still be highlighted. If we're executing a libc function, I want to have the highlights carry over. Unfortunately, I'm 90% sure that pulling that off either requires making use of whatever hacky core tricks were used in the `binja_tweaks` plugin (which I'm not even sure will work) or waiting on the relevant features to be added to core in 1.2 (at the soonest).

7/18: [Binjatron PR](https://github.com/snare/binjatron/pull/12#event-1166877568) merged. Hopefully I never need to touch it again. Admittedly, snare has indicated that he hasn't had much time to work on it, so further maintenance might still fall to me.

Realized that in order to properly do the picoctf binaries, I needed a way to pass arguments to the binary. Probably should have been in there already. That's been implemented using Binja's native guis. It means there's no way to store history, but it also meant I didn't need to write an entirely new QT module

The writeup for the first of the binaries is done. I've been trying to record a video of the third one, but Voltron doesn't seem to like passing certain things as arguments to `run`. That's not at all surprising - I wouldn't let my API handle a bunch of weird non-ascii bytes either. Nonetheless, it's going to require a workaround. Maybe I can write the args to a file, then tell GDB to read it?

7/17: It's pretty clear that the symbolic execution featureset I want to emulate is [Ponce](https://github.com/illera88/Ponce), but in Binary Ninja, backed by Manticore. When you phrase it that way, it almost sounds easy.

Added PowerPC support to the explanation plugin. PowerPC should be the next architecture added to Binja, so this hopefully saves some time down the road.

The architecture reference plugin is now broken due to the changes to the calling conventions API. At least that's one thing I know needs to get fixed.

Struggling to figure out where I should go from here. I don't want to risk building a bunch of features that will be dependent on Manticore features that won't be stable until after this project is ready for release. I can work on the sensei wrapper, but I don't want to ship code that relies on bugged API functions until those bugs are fixed. The only other thing I can think of that's potentially impeding progress is getting the binjatron PR merged, but snare hasn't responded to any of that so far.

I suppose I could try to add msp430 support to the debugging tools so that people can actually do all of microcorruption using it, or add heap support to the memory viewer. Not sure how much value either of those would add.

Scratch that, fixing the architecture reference plugin is roadblocked too. The "fix" for the calling conventions introduced several API bugs. I've [opened an issue](https://github.com/Vector35/binaryninja-api/issues/739).

V35 pushed [a fix](https://github.com/Vector35/binaryninja-api/commit/b7c5486f26386c7c165b9b05cc2d6800db082b6f) to the calling convention issue. Hopefully they'll be prompt about [the headless plugin issue](https://github.com/Vector35/binaryninja-api/issues/740) as well. I've added a sample binary to the binja_sensei repo, but I'm starting to question whether writing my own mini-ctf is really a good strategy. Probably better to incorporate an established set of challenge binaries. SmashTheStack or some other wargame is an option, but I'm not sure it's justifiable to write a plugin for any specific wargame in particular. If only microcorruption had been written for x86...

It looks like msp430 support definitely isn't happening. msp430-gdb doesn't support Python, and even if it did, Voltron probably wouldn't work with it. Oddly enough, there's a python module that's supposed to allow interfacing with msp430-gdb via a remote server, but it's not powerful enough for me to reimplement voltron using it, even if that sounded like a remotely good idea. I suppose my best bet will be to ask around to see if anyone I know knows of a good set of public domain crackmes.

Currently a bug in the way Binja handles MLIL SSA form arising from the additions of `cdq` to the x86 lifter. I submitted [an issue](https://github.com/Vector35/binaryninja-api/issues/741), as this breaks part of the explanation plugin.

According to my contact at ToB, [PR 371](https://github.com/trailofbits/manticore/pull/371), which adds the memory read/write hooks I've been waiting for, should be merged in the next couple of days. Apparently the API is still going to be volatile for the next couple of weeks. I'll be sure to structure my code so that all the manticore features are more or less drop-in - not that I wouldn't do so anyway, since the Binja API isn't exactly stable either, and highly modular code is definitely the only way to stay sane with a bunch of unstable dependencies.

I think the best way to go to show off the full suite of tools will be to use the [PicoCTF 2013](https://github.com/picoCTF/2013-Problems) binaries. They're MIT licensed, and the overflow challenges fit quite nicely with the kind of things the dynamic analysis tools are well suited for.

7/14: The issue with flag preprocessing arises because we can't always follow the program execution up to the place where an instruction was set. If there are multiple codepaths that can bring us to a block, then the SSA form will create the variable using a phi function. I guess this means I need to finally get around to writing functionality for the SSA instruction forms if I want to be able to fix this. The real question is: how on earth did I not see this coming?

Pretty sure SSA will sometimes recurse infinitely if I try to follow it all the way back all the time, so I'm just going to fall back to listing the flags instead. However, now I've discovered that one of the instructions I thought was unimplemented is actually used to implement jump tables, so that will need to be fixed.

I haven't found it in the wild yet, but I'm guessing it's possible for temporary registers (as well as conditionals) to be sourced from Phi functions. I should look into that, since pointing back at the same instruction could definitely result in infinite recursion. I'd also consider memoizing the function to get instructions from the current function, which would improve our speed over large functions, but it's probably not worth it unless someone complains. Relatively large functions take a max of like two seconds to parse, and I feel like I need the extra couple of hours it would take to write a custom memoization decorator, plus binarydata callbacks to clear the cache whenever the binary gets patched, are worth more than the couple of seconds it would save anyone who uses this plugin.

Updated temporary register handling to match the convention used for temporary flags

[Added the explanation plugin to the official repository](https://github.com/Vector35/community-plugins/issues/5). Hopefully any remaining bugs will be shaken out before the big release of everything at the end of the summer.

7/13: Binary Ninja now has a [metadata api](https://github.com/Vector35/binaryninja-api/blob/dev/python/metadata.py)! Unfortunately, we've been asking for it for so long that I've entirely forgotten what I wanted to use it for.

The explanation plugin is more or less good to go right now, but I feel like it might be helpful to add boilerplate for a couple more architectures, plus a way to view the flags an instruction sets, before properly committing it to the plugin directory.

Turns out "Boilerplate for a few more architectures" and "a way to view flags" was an entire day's worth of work. In my defense, if ARM's docs were easier to parse, it wouldn't have taken as long. Long story short, the explanation plugin now has extremely rudimentary support for all the architectures that Binary Ninja supports, plus MSP430. I won't stake my life on all the instructions being perfect, but hopefully it'll be easier to convince people to commit fixes of a few lines to the json files than it will be to get them to add an entire architecture all on their own. Additionally, the viewer now displays the flags that Binary Ninja claims the lifted IL reads and writes on each instruction, but I think the IL might be a little bit overzealous on the set flags. Not my problem, fortunately.

While everything seems to work, I just increased the surface for bugs by a significant factor, so I'm not going to submit to the community plugin directory until tomorrow. Might even write a small script to sequentially explain every instruction in a function just to shake out any lingering bugs that might have snuck in there.

TODO: Consolidate newlines between html and qt✔️; fix preprocess_flag issue that arose during stress test✔️

7/12: Fixed the bug with CPU Flags. I'm guessing that it only occurs on x86 with the direction flag, since Binary Ninja seems to have pretty good support for abstracting away the rest of them. Maybe I should try this on other architectures to make sure there aren't any LLIL behaviors produced by lifters that aren't quite as good as the x86 lifter that can break my code.

[interesting project](https://github.com/joshwatson/emilator) for executing LLIL directly. Not sure if this relates to the manticore PR or not.

Turns out the UI handles all the type conversions itself, but if it's not in the API, I'm not going to bother re-implementing that functionality in the explanation plugin. They might change that someday, but until that happens, integers can just always be displayed as hex. I think it's more important to prioritize being able to work without pyqt

Added [a fallback gui](https://github.com/ehennenfent/binja_explain_instruction/blob/master/native_gui.py) to the explanation plugin that takes advantage of the fact that you can apparently put some limited HTML into the boxes provided by the `show_message_box` function in the Binary Ninja API. It blocks the UI, but it also doesn't take mountains of effort to get working on various platforms like PyQt5 does. I predict that from this point out, I will be the only person running the PyQt5 version of this plugin.

Added super rudimentary MIPS support. Links to individual instruction docs would be nice, but I can't find anything that isn't in a PDF

7/11: The explanation plugin is not structured very well to handle folding multiple LLIL instructions into one explanation. It just wasn't something I anticipated when I initially started. It seems like I've got two options now: Restructure all the explanation code to handle multiple instructions, or add a separate function that will handle explaining multiple instructions separately. I suppose I'll branch off from master and experiment with both.

The folding function is really just a filter because there's no way to represent atomic operations in the LLIL. Might be useful to add; I should ask on the slack. I've discovered an issue where jump destinations are sometimes wrong if I use LLIL (because conditionals are folded into LLIL_IF) but the conditionals aren't available in the lifted IL. In short, I can't win and I'll have to use both of them to handle any sort of jump in the binary.

I think I've finally eliminated temporary registers and flags from the explanations. Also spent a solid hour writing a [massive document](https://github.com/ehennenfent/binja_explain_instruction/blob/master/IL_MANIFEST.md) that lists off all the ways in which the plugin uses the various intermediate languages to generate explanations. It's fairly high level, but hopefully it will either help people sniff out things I might be doing wrong, or provide beginners a good jumping point from which to start in the future.

One thing I thought would be interesting to build is a plugin that uses SSA to visualize the traceback of a register's data flow, but unfortunately, I'm running up against the lack of IL/assembly specific UI features. If you try to highlight a single instruction in SSA form, there's a reasonably chance that will highlight a massive block of phi functions, or a big block of temporary variables, or something else that's not at all useful. However, I think I've already done enough complaining about the UI, and it's not like it'd be updated before 1.2 anyway.

Found a bug! -- Sometimes LLIL_FLAG doesn't have a source with an actual address (like if it's a cpu flag, or just not an LLIL instruction). Need to fix that, esp. to properly incorporate raw CPU flags.

7/10: Switched the architecture reference plugin to display an HTML report via Mako templating. It doesn't look any prettier (lack of advanced styling in Binja?) but the template itself is an order of magnitude more elegant than what I was doing before. That makes me feel a lot better about releasing the code, and reflects a lot better on everyone involved.

There's a cool 64-bit decompiler called [fcd](https://zneak.github.io/fcd/) I could think about incorporating, since [retdec](https://github.com/hugsy/binja-retdec) only has 32 bit support right now. However, the only way to get it is apparently to compile it from the source, and I don't want to train beginners to be reliant on a decompiler when they already have the intermediate languages making everything simpler.

Just stumbled across some [great docs](https://github.com/nbsdx/binja-ui-api/blob/master/HowToPyQt5.pdf) for installing PyQt5 on various platforms. Apparently there was already a UI framework out there, it just wasn't included in the community plugin repository. Nonetheless, it's probably best that we're using floating windows rather than trying to inject things into the main window.

The explanation plugin now follows temporary flags and registers back to the source. However, there's an edge case in there where one of the registers used to set the temporary flag/reg could change between when it's set and when the jump is executed. I haven't come across it yet, but I should find a way to account for that before I go and make the claim that this is technically correct. I'm not 100% certain how I'm going to display that cleanly in the interface, but I'll figure it out.

Discovered that there's also an issue with idiv where the LLIL sets two temporary registers, then immediately sets two registers to those temporary registers. Seems unnecessary, but since I can't change the x86 lifter, I'm going to have to fix it in my code instead... Also, the traceback caused there is because it's not sourced from an LLIL_IF, so we're using lifted IL instead of low-level IL, and thus the SSA form doesn't exist

I could probably just change the default back to Low-level IL, and only use Lifted IL when there's no LLIL available. Worth a try. Edit: Why didn't I do this sooner? It doesn't seem to break anything, as far as I can tell. That's the traceback out of the way, but I still need to finish off all the items above tomorrow.

7/7: Looks like there's a bug in the repository manager where it doesn't work from within a plugin. I suppose that isn't *too* surprising.

Fixed conditional instructions in the explanation plugin so that setcc and cmovcc no longer require multiline explanations, and jumps are handled in a way that's more reliant on the API. I'd still like to be able to eliminate temporary registers and flags from the explanations, but that seems like it'd be tricky at best. I think that in theory, I can just find the most recent LLIL_SET operation for a given register, then examine the source operand for that, but I don't want to re-implement all their dataflow stuff myself, and it seems like there isn't a great way to do that via the API right now. It might be possible to do this more reliably using the SSA form, but if that's the case, I may have screwed this up from the very beginning, as it would take a lot of reworking things to switch over to SSA.

Submitted the syscall annotation fixes as [a pr](https://github.com/carstein/Syscaller/pull/1) to the Sycaller repo. Fingers crossed that it's merged within a few days. Pointed out some issues with plugin paths on the Binja slack; not sure if they've been noticed yet.

Cleaned up the architecture cheat sheet a bit and added a few more features. I'm not sure if I should consider rewriting it in HTML. It would provide some meager gains in terms of aesthetics (and would make me feel better about people seeing the code) but it's not a lot of gain for the amount of effort required (ie: entirely rewriting the plugin).

Didn't want to start something in the last hour that I would have to leave unfinished all weekend (and for that matter, the to-do list above is basically done), so I started poking around recent Manticore developments instead. There's a [really cool pull request](https://github.com/trailofbits/manticore/pull/364) that adds support for symbolic execution over Binary Ninja's low-level intermediate language. This looks like it could be fun to incorporate, although the taint analysis features are still a little bit lacking, so I'm not even certain what sort of features would be useful for beginners.

7/6: I've given disassembling the stack all the attention it deserved and determined that it's not going to be included in the shipped version. While I can hack it into working, I can't do so without having such an unintuitive UX that it will be too confusing for beginners. As it turns out, it's entirely possible to create a Binary View with /dev/null as a backing file, then write the contents of the stack into that and create a function at wherever the instruction pointer first lands when it moves into the stack. However, due to the way Binary Views work, doing so involves first switching to the stack viewer and registering the view in the toolbar so that the plugin can get access to it even when it's not displayed. That's unintuitive enough already, but to make matters worse, Voltron is bound to whatever view was first associated with its sync callback, so it has no way of highlighting the stack disassembly, which rather defeats the purpose of having it. Finally, it's rather expensive (though not prohibitively so) to update the analysis for the stack after every single instruction, so the current implementation copies the stack data exactly one time and just assumes that it won't change. I left the module in there (with instructions on how to use it if it's re-enabled) so people who are motivated enough to mess with the source code can have the option of subjecting themselves to the multistep process of getting it to work. I don't think it'll be enabled by default unless we get some changes down the line that make it easier to get the current binary view from outside of a callback, or, ideally, get a way to shove the stack data inside the existing binary view where Voltron will still be able to get access to it and addresses will actually map to symbols.

Patched some bugs in the explanation plugin that were caused by changes in the way I use the API. Nobody yelled at me for them, and they were only up for a few hours, so hopefully nobody was negatively affected by that. Also created a fork of one of the syscall annotation plugins and patched in support for 64 bit. However, even without that, the forked code didn't actually work most of the time since it had no way of handling cases where Binary Ninja can't actually figure out the value of one of the registers immediately preceding the syscall. I fixed that, but I'm questioning whether I should submit this as a pull request or commit to maintaining this patch myself. I won't make a decision until tomorrow, since there could still be lingering bugs. (Side-note: the `breakpoints_and_maps` function in one of my statically linked test binaries loads ebp into eax, then performs a syscall?? I have no idea what the context is for that, but I'm glad I didn't have to write it.)

Added a little bit more documentation to binja_dynamics. It's not exhaustive, but realistically, I'm gonna need to make a tutorial video (or a guide with a lot of screenshots) for the wiki in order to properly explain what everything is and how it works. I'll probably have to do that at home (nicer microphone), which means getting everything set up on a VM at home as well, but I'll just have to treat that as a good opportunity to make sure that the install script works even when I'm deliberately tempting the demo gods.

There's a bug in the handling of LLIL_IF that causes certain instructions to invert their jump destinations (because I use tokens). Shouldn't be impossible to fix, although the fact that set and cmov wrap to such big blocks of LLIL are going to be frustrating...

Added line numbering to descriptions for large block of LLIL, and added a halfhearted fix to the incorrect jump destinations. I'm not checking it off the issues list yet because it needs to provide something more useful than the LLIL line numbers.

Started working on a wrapper script that uses the RepoManager API to handle multiple plugins. Shouldn't take long to flesh out tomorrow, although I can't clone repos that aren't public, which is going to be problematic.

7/5: Have not accomplished much today. I've determined that the official GDB docs just say that breakpoints will be automatically added in child processes and provide no guidance on disabling that, so I'm not confident there's even a setting for it. Might try asking some friends or a stackoverflow post as a last ditch effort, but I might just need to tell people that they can run `delete; continue` in the gdb console to get the child process to run properly. I got the script to compile GDB from source working on Ubuntu desktop, so that's one victory at least. Took longer than I was expecting, to say the least. Finally, I've been looking into displaying code on the stack in real time within Binary Ninja. It's definitely not something the API was designed for, but it could still be possible to hack that functionality in. The first issue is that Binary Views won't allow you to create segments (well, segments that you can read to or write from) that don't exist in the actual binary file. If they did, I could just create a new segment corresponding to the stack, write the contents of the memory there, and create a function at the correct offset as soon as the instruction pointer jumps into the stack. Since that's out of the question, I've attempted to create a custom Binary View that just holds an empty file in memory for backing instead, that I can then use to create a very compressed representation of the memory. That way, I don't have to overwrite the actual binary to store the stack contents. Unfortunately, it looks like there's either a very subtle bug in my code, or Binary Ninja's core binary only expects there to be one file that corresponds to all the binary views open. I'll look into it more, but I'm not sure this feature is going to be something I can implement in this version of the API.

Maybe core follows the chain of parent view up? So instead of operating on the filemetadata from the actual view, it operates on the file metadata from the raw view?

Okay, well I now know that BNCore follows the parent_view pointer before actually getting the file metadata, but even when I create a parent view that also has its file metadata pointing at my test file, it doesn't work. I think a reasonable guess is that this just isn't going to work with the way core is currently architected. Maybe it'll get added eventually when Vector 35 decides the time is right to put some resources towards dynamic analysis, but that's post 1.2, so it will probably be far in the future.

Wait... I can't read anything from the stub file I use for backing, but I *can* write things into this buffer. Maybe things happen to be broken in just the perfect way.

This might actually work. It'll take further testing tomorrow, I'm still not 100% sure I'm right, and there's a good chance it'll break in the future, but we might be alright for now. We'll see how well actually building this works tomorrow.

7/3: Got approval to submit the explanation plugin to the Vector 35 people for feedback. I'm sure there will be a much bigger pile of bugs to work on by the end of the day --> There's a [folder full of instruction descriptions](https://github.com/radare/radare2/blob/master/libr/asm/d/x86) in the radare repo, but I don't know of a good way to use those, since they're GPLv3.

Fixed some issues with binjatron and LLDB sync. LLDB now can get stdin from the terminal emulator, but stdout doesn't work. I'm not sure if there's something I need to fix about lldb, or if I can fix something in the terminal emulator to make both gdb shells and lldb stdout work.

The bad news? Highlighting user input to the binary no longer works. The good news? Spawned shells in GDB now bind correctly to the pseudoterminal, and both stdin and stdout work correctly. Turns out it *was* something I needed to fix in the terminal emulator to get both gdb and lldb working. The dirty designation on the file descriptor wasn't getting cleared correctly, so I just got rid of it. I could try to put it back in later, but since it's apparently not necessary, it probably isn't worth it just to have highlighting. Not everything is perfect, though. Since lldb doesn't have follow-fork, shells don't work in it. With GDB, I still can't get rid of the dumb issue where it tries to set breakpoints in the child process. It seems like such an oversight for there to be no way to turn that behavior off, but I can't find anything...

6/30: Weird to think it's already the end of the month. Haven't gotten as much as I was planning done so far today, but I've checked at least a few things off the to-do list.

As far as I can tell, the explanation plugin is good enough for initial release. The [github page](https://github.com/ehennenfent/binja_explain_instruction) will go public as soon as we get approval.

6/29: Most of the IL has support, although I keep finding instructions that don't have any equivalent in the LLIL. Once I figure out how to get the code to understand flags properly, I should work on refactoring things so it'll be easy to support additional architectures. That way, I can have LLIL be one architecture and x86 be another, which would theoretically make it nice and easy to add support for more by copying and pasting code .
I know the following primitives don't work properly yet:
* Jcc ✔️
* SETcc ✔️
* CMOVcc ✔️
* CMP ✔️
* TEST ✔️
* LLIL_TEST_BIT ✔️
* LLIL_JUMP ✔️
* LLIL_FLAG_BIT ✔️
I should also add numbering to the description for the multiline conditionals, or if possible, do something to make the descriptions a bit more straightforward. Can I get rid of those temporary variables?

Updated the way the documentation works to make it significantly less likely to find a bad url for an instruction. Still need to do the architecture refactor and improve the way x86 handles certain instructions. I also need to refactor all the dynamic code to use the proper plugin path grabbed from the api (even though it's completely undocumented). While I'm at it, I should add syscall annotation into withzombies' code.

Started building a to-do list. There are more things than I thought. See above.

6/28: Been working on the instruction explanation plugin. Made it recursively explain nested LLIL instructions, since that seems to be the way that binja does it. Interesting questions for a possible extension would be: is it possible to get the corresponding LLIL instructions for an MLIL instruction, and is it possible to get the actual display state of a constant rather than the default hex.

As it turns out, it probably won't be possible to get the corresponding LLIL instructions for each MLIL instruction because the mapped_mlil_instruction attribute of each llil instruction maps to a *mapped_mlil_instruction*, not an *mlil_instruction*. Update: This has been changed in the dev branch, but I haven't incorporated it yet.

The plugin for explaining instructions now covers roughly half of the Low-Level IL instructions. That's enough for it to successfully explain most common instructions, but a lot of the weird ones it still doesn't understand. Hopefully that won't take too long to finish off tomorrow, although it won't be as quick as the first half, since most of the remaining instructions are the ones where I don't actually understand what they do.

6/27: As it turns out, code execution on the stack works just fine, and by some miracle, executing 32 bit binaries seems to work just as well as executing 64 bit binaries does, despite the disparity in the amount of testing I've done. I added highlights for the instruction pointer whenever it lives on the stack instead of in the program. What would be really cool is if I could detect whenever the instruction pointer moves onto the stack, then create a new label in binary ninja that corresponds to a live disassembly of the stack contents. That way, it would be easy to continue following the progress of the program within binary ninja. It requires learning an entirely new portion of the Binary Ninja API (and might not even be possible) but it could be worth a shot.

The LLDB segfault issue doesn't seem to happen in lldb-3.9 (3.8 is the default version installed). That would be great, if lldb 3.9 supported binjatron... It *mostly* works, but some commands fail - unfortunately, it's vaguely important ones, like "next instruction" and "continue". I don't think I'm going to get out of this one without either patching Voltron itself, or just saying "Sorry, no lldb support".

"No LLDB support" it is. I'll roll back to 3.8, make sure that everything is equally compatible with GDB and LLDB, and just say that lldb isn't going to work until Voltron works with LLDB 3.9. Given that Voltron hasn't been updated in a while, I don't think that will be anytime before the end of the summer, but I might file an issue to see if it'll get snare's attention. As it turns out, you can redirect lldb stdin `settings set target.input-path /dev/pts/<n>`, which I suppose is useful to know, even if it gets us absolutely nothing now...

ToDo for tomorrow: Finish fixing lldb support so the toolbar picker gets set up properly if there's already a debugger open when binja gets started and we run the proper commands for each debugger. Will require a get_version command to be added to the binjatron extensions.

6/26: Documentation and bugfixing will be an ongoing task, but there are unlikely to be any groundbreaking updates on that front for a while. One thing I've been wondering about lately is the [abundance](https://gist.github.com/withzombies/d4f0502754407b22da02664d4eb2fbae) of [annotation](https://github.com/carstein/Annotator) [plugins](https://github.com/HascoetKevin/SyscallsIdentifier_BinaryNinja) that exist for Binary Ninja. Worth noting is that they all use the built-in comment-based annotations, which are okay for noting string references, but look horrible when used at length. Not to mention that there's room for the descriptions some of them add to be a little bit more readable. I suppose there's probably room for a hypothetical "Explain Instruction" plugin that pops up a nicely formatted window with:
* A one line English description of what the instruction does ✔️
* A link to the [x86 docs](http://www.felixcloutier.com/x86/) ✔️
* The equivalent LLIL/MLIL ✔️*
* The output of one of those annotator scripts that calculates as much as it can of the register state immediately before execution. ✔️
The question now is whether or not that would be a good use of my time. It certainly counts as an educational tool, so I suppose it falls within scope. However, it has a cost both in development time and maintenance time. Since nothing on the roadmap needs to be done *immediately*, I'll push that stuff back to tomorrow and work on this for the rest of the day.

Got most of the above implemented, but it's rough around the edges (obviously). It's easiest to use the LLIL to figure out roughly what an instruction does, but there are issues with that. Sometimes one instruction maps to two LLIL instructions, sometimes there's no llil instruction mapped for an instruction, sometimes it's a little bit deceiving as to what an instruction actually does just based of the LLIL operation. I suppose I can reasonably say there's some value added, but it needs more, and I don't want to burn too much time on this when there are still so many issues with the dynamic tools. Not to mention that it would be nice if the gui looked a little less ugly...

Current Roadmap (For 6/27, technically):
* Fix Traceback parsing ✔️
* Test code execution on the stack ✔️
* Fix LLDB Segfault ❌

6/23: I somehow forgot to do all but the most cursory of updates until around 16:59 yesterday, so I'll start off today by making note of all that. I started off by adding documentation to most of the code that I've written. Much of it is inadequate because I wrote it as an after-the-fact explanation of how everything works, not a real-time log of all the lines that can cause bugs and how they were fixed. It might be up to snuff for your average open source project, but it could still stand some improvement if this project is going to be targeted at beginners who might need to consult the code to understand everything. And of course, that's only the documentation within the code itself - a set of comprehensive README.md's is still in the works.

Most of the rest of the day was spent implementing the voltron improvements planned on 6/21. I removed as much of my code from binjatron as possible, and restructured the whole thing so that the only modifications to binjatron are a couple of extensibility functions that allow my plugin to patch in a bunch more code without needing to modify binjatron itself. Admittedly, the extensibility modifications were almost as long as the original code, but hopefully I can get away with that since they're more general-purpose. I also improved the handling of voltron closures, then wrapped the whole thing up in a pull request and submitted it. I know bundling different features into one PR is frowned upon (to say the least), but hopefully I've curried enough favor with snare that he won't mind. If not, we'll have to figure something else out, because maintaining an independent fork of binjatron sounds unsustainable at best.

Today, I think I'll work on finishing up documentation (readme's) and testing how we handle code execution on the stack.

6/22: More of a long-term maintenance day than anything. Submitted [a PR](https://github.com/snare/binjatron/pull/12) that merges some of my changes back into the original Binjatron repo. If that gets merged, I shouldn't need to touch snare's code myself anymore. Also added a bunch of documentation to things that needed documenting.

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
* *Start* adding proper documentation ✔️
* Migrate code on Gitlab to a private GitHub repo ✔️

As it turns out, the GDB issue was a bit more substantial than initially anticipated. Basically, commands issues by the voltron server don't have the same tty as the gdb process, so it refuses to read from the correct terminal. My solution for this was to write a barebones terminal emulator in python and tell gdb to connect the process to that tty instead. It's not as simple as just using the gdb window, but it was the only thing I could get to work. Even if you force gdb to use the pseudoterminal it currently lives in, the call to read either only takes one character or requires you to paste your input in. That's maybe not the worst problem from a usability standpoint, but it's sufficiently bad UX that I'd rather avoid it. Now, the other issue is that this won't work at all for lldb, so I'll have to implement a switch that toggles the terminal window depending on which debugger is in use. However, that's for another day.

6/19: Back from a week's vacation. Been working on an install script. So far, it appears that even though everything works fine on Ubuntu server edition (via X forwarding) several things break on the Desktop version. So far, I've identified that the icons don't show up properly, and that voltron has trouble syncing when first run. Edit: They updated the way plugins are initialized. That's why icons weren't showing up - the file paths were no longer correct.

Added highlight-on-change to the memory viewer, and altered the way new memory is written into the viewer so that we don't get little bits of duplicated memory showing up at the end every time we shed a stack frame.

Was reading about DWARF information, which prompted me to try out the tools with a stripped binary. It did *not* go well... Turns out Voltron really doesn't like trying to get the backtrace from a stripped binary, even though lldb itself has no problem with it. I'm not really sure if there's a way to fix this without submitting a PR to Voltron. Unfortunately, a lot of CTF binaries are stripped, so this is going to be kind of a necessity if we want the tools to be widely useful. Even more unfortunately, it looks like I wont be able to work around this by catching the exception or manually figuring out the backtrace from memory, since the bug in Voltron(?) *literally makes lldb segfault*. However, it's not one of those nice simple bugs that causes a segfault *every time*. If I've already run the binary from within lldb once, then left it open, it doesn't break when I run it from binja/voltron. Likewise, it doesn't break from the voltron cli, despite using the exact same commands as I'm using...

6/9: Submitted [a pull request](https://github.com/snare/binjatron/pull/11) to binjatron that fixes the oldest issue in the repo. It was actually just a few simple lines. Ideally, I'd like to get all the binjatron extensions I've added (not the gui features, just the binjatron modifications that allow them to work) merged into the original repo, since maintaining as few of the binjatron features myself sounds like it would be a good plan for the long-term survival of this project.  Update: PR merged. That's one step in the right direction.

Added hyperlinking to the traceback viewer so you can now click on addresses and be taken right to that place in the binary (if it exists)

Added some truly nasty threading stuff so that if retrieving the program state fails (usually because it's just made a syscall and is living in kernel-land) we can get a callback from binjatron to update the registers and memory as soon as syncing starts to succeed again. I'm not sure if anyone has ever had a use for `execute_on_main_thread` before, but I'm glad it's in the API. Also changed the way repainting the memory window works a bit, because apparently it was getting repainted 8(!) times per update. That has shaved a lot of time off the process. Not the full redesign I was planning on, but still worlds better. I should nonetheless probably think about making the update process as efficient as possible so scrolling will be nice and quick. Admittedly, it's possible the current efficiency is fine, since X11 forwarding is probably introducing a bunch of the lag, and even that isn't nearly enough to make it unusable.

Added the bss section to the viewer. It seems to work, but I can't be too sure since the binary I've been using to test doesn't seem to utilize the bss section all that much. Update: it works

6/8: Fixed some of the highlighting issues and locked rows to even multiples of 32 bytes, so the addresses will stay somewhat consistent even if the stack grows by a weird number of bytes.

Added a traceback viewer that parses the current return address from memory to make it easier for rookies to spot. Hopefully that will minimize the amount of time it takes anyone who doesn't understand what "little-endian" means to figure out where the return address is stored in memory. Added a tab to the register viewer that uses Voltron's handy dereference feature to display what each register is pointing at.

It may be possible to add individual variable annotation as well. It'll make the color blending problem [4](https://en.wikipedia.org/wiki/Four_color_theorem)x more obnoxious, but it would be cool if you could see exactly how big a buffer was in memory, and watch as the bytes you provide the program overflow the buffer. Might need to rely on Binja's type annotation, which is probably going to be in dev for a while. That said, we're already at the point where the interface does everything microcorruption does, albeit sluggishly. Assuming I can write some more performance into the memory viewer, it could be fair to say that this is close to being in a state where it'd be worth showing to people.

Todo: Add hyperlinking of addresses to relevant places (traceback, parsed return address, registers?); sync up highlighting between stack viewer and values displayed in other windows.

6/7: There are a lot of things about the memory viewer that are less than ideal. First of off, it repaints all the data <s>after every instruction</s>, which is pretty wasteful. It'd likely be unsustainable for programs that store large amounts of data on the stack. A rewrite could not only make this more efficient, but also make it easier to display changes. <s>Second, when the stack pointer updates, it shifts the data to keep the stack pointer at the first index. This makes things very confusing, but it also wouldn't make sense to fetch the entire stack segment, since we'd just be showing a bunch of uninitialized memory most of the time. Perhaps the solution is to pick a modulus and then only fetch new memory in increments of RowSize.</s> <s>Third, the lack of a consistent addressing scheme makes it really difficult to consistently remove the correct highlights. I think I might need to extend selections and rebuild everything using named selections for each register.</s> <s>Fourth, since the stack is little endian, the values display backwards. This is exactly what one would expect, but it could confuse beginners a lot. Maybe I should have another window that displays the current traceback (including stack frame number) and return address (as properly formatted hex)?</s> Fifth, I'll need to implement some sort of color mixing to get overlapping highlights to work properly once I add in highlighting for taint analysis. However, color mixing will mean that I can't just have a color glossary to indicate which highlighted value is which, which means I might need to add in tooltips as well so beginners can keep track of everything.

Been looking into how taint analysis is going to work. Seems like I'll have to use MLIL to find all the calls to read and figure out what the parameters are, then hook each of those in manticore and mark all the bytes they touch as tainted. Then I'll have to do the same with any command line arguments, file input, etc.... Not to mention that scanf will break this. Angr at least supports scanf, but it also doesn't really have any taint analysis tools. I'll then need to build a table of all the tainted memory addresses everywhere in the program state, cache it, and display that in real time within the memory viewer. Unfortunately, that introduces a whole heap of problems. First off, I don't really know how to structure that table, since path enumeration isn't going to execute the program the same way lldb/gdb would. Update: a friend from ToB has suggested I take a look at [this example script](https://github.com/trailofbits/manticore/blob/master/scripts/verify.py) that syncs up gdb and manticore. If I can get something like that to work with the taint analysis features, I should, in theory, be able to get this to work in a fairly intuitive way.

6/6: Polished the memory viewer a bit. Now displays the correct addresses, only shows the portion of the stack that's currently being used, and has rudimentary support for highlighting blocks of memory. Fixed the single instruction lag, which was resulting from two incorrectly ordered function calls I had forgotten about.

6/5: Extremely basic hex editor is working, although things are still very clunky. Updating memory from the stack has the same problem I ran into with the registers, where the memory values displayed lag one instruction behind the ones displayed in voltron. I won't have time to fix that until tomorrow. Lots of things are rough around the edges (like the stack growing in the wrong direction), but at least it's working.

6/2: Made register window initialization a bit nicer, should be down to one click now and check for running voltron daemons so we don't get nasty crashes. Looked into adding an option to switch between lldb and gdb, but gdb support requires recompiling with Python2. I hate having this problem...

gdb has been recompiled and now mostly works. The read syscall, however, breaks it. I may leave this on the table for a while and instead focus on getting the flag display working, and perhaps taking advantage of voltron's dereference feature to add some extra context to the register viewer.

Upon doing a little digging, it seems that both Binja and other projects on github use the QAbstractScrollArea to implement the hex editor.

6/1: Finished the frontend for register display, although it's still rough around the edges. Trying to get voltron to spit out the registers now. Having issues getting voltron to start on some binaries...

Voltron only seems to work on 64 bit binaries right now, but that's an issue for another day. Retrieving register values works satisfactorily, and the gui highlights changes. The highlighting is kinda hacky, so I'm not looking forward to redoing it all if/when I incorporate taint analysis...

For tomorrow: Consolidate commands so rather than clicking on seventeen different toolbar buttons, the user can just click "Enable Dynamics" or something like that.

5/31: Spent most of the morning trying to get voltron notification callbacks working again. Turns out, the folks on the slack think it's most likely a bug in Binary Ninja itself. Filed an [issue](https://github.com/Vector35/binaryninja-api/issues/705), hopefully it will be a simple fix. Unfortunately, no one from Vector35 seems to have logged in today, so it's possible that will be stalled until tomorrow.

V35 fixed the bug; spent much of the afternoon working on a gui to display register values. Needs type conversions set up, and all the UI plugins need some debugging done to figure out why not all of them can exist on their own. ie: register window closes instantly unless some of the *other* plugins are running?!?

5/30: [binja_toolbar](https://github.com/ehennenfent/binja_toolbar) plugin now works out of the box. Will be using this for the debugger controls.
Currently there are about a thousand different ways to architect the dynamic analysis tools, and I'm not sure what the best way to move forward is. Put slightly differently, there are a million different dynamic analysis tools, all of which are designed for different things, and no single tool has exactly the featureset I'm looking for.
* [Triton](http://shell-storm.org/blog/Triton-under-the-hood/) has some cool taint analysis tools
* [python-ptrace](https://python-ptrace.readthedocs.io/en/latest/index.html) would let me write a simple debugger from scratch
* [gef](https://github.com/hugsy/gef) has a really powerful debugger, but writing a plugin for it might be reinventing the wheel
* [binjatron](https://github.com/snare/binjatron) does a bunch of this stuff already but I'd probably have to fork and modify it rather than being able to import it directly, which is less than ideal.
* angr and manticore can probably do a bunch of these things too, but they're not designed to be used strictly as debuggers.
Rather than make actual decisions, I've pushed a plugin to allow binja to open terminal windows with a given command. Only 40 lines. Going to experiment with incorporating this into a binjatron fork.

Incorporating binjatron into the toolbar has actually gone fairly well so far. There are some weird issues where lldb doesn't want to print out the stdout from the binary when voltron is running sometimes, but I'll look into that tomorrow. It's possible snare knows something about it. A good feature to add would be to force the xterm window to the front whenever the binary is waiting for input. Seems like it would probably be fairly hard to find a consistent way to do it though.

5/25 I found a plugin called [BinjaDock](https://github.com/NOPDev/BinjaDock) that lets you create your own UI windows. Bless.

Got BinjaDock and binjatron to work over X forwarding. Needs to be a lot more It-Just-Works™

## Known Issues
* <s> lldb doesn't always print out the stdout from the binary when Voltron is running.</s> (Fixed via pseudoterminal)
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
* Stripped binaries cause LLDB to segfault when retrieving information from Voltron, but only using *my* client implementation.
* <s>GDB tracebacks from stripped binaries don't format correctly</s> (Fixed)
* <s> Highlights sometimes behave strangely when skipping over instructions that change the instruction pointer</s> (Unable to reproduce)
* <s>LLIL_IF gets mishandled to sometimes produce inverted jumps</s> (Fixed)
* <s>Temporary Flags and Registers can occasionally lead to inaccurate explanations for conditional jumps (see 7/10) </s> (Fixed)
* <s>Some instructions (like idiv) implement temporary registers in a way that still leads to garbage explanations </s> (Removed)
* GDB attempts to restore breakpoints when switching between binaries


## Milestones
* PoC plugin integration (Binjatron, Symbolic execution, Syscall annotation) ✔️ (Plugins work)
* Dockable windows ✔️ (Docking works, though I'm not using it)
* Add Voltron controls to Binja GUI ✔️
* Retrieve registers and stack frames from Voltron ✔️
* Display stack frames and register state cleanly in interface ✔️
* Highlight relevant features of stack frames (individual variables, return address, etc) ✔️ (See [[Binary Ninja Training Tools#Visualization|Visualization]])
* <s>Rudimentary taint analysis visualization (from user input) (On hold until new manticore features are released)</s> (Intractable sync issues)
* Install script that works out of the box on a fresh Ubuntu VM ✔️ (Working now, will need to keep this up-to-date)
* Extensive documentation ✔️
* Tutorials and writeup ✔️
* Clean up and document for release
* Visualize symbolic analysis traces over instructions (Stretch goal)
* <s>Expand function call annotation from plugin</s> (Unnecessary thanks to MLIL)
* <s>[MicroLathe](https://github.com/lunixbochs/microlathe) integration (Stretch goal)</s>


## Visualization
### Implemented
* Highlight-on-change registers
* Highlight-on-change memory
* Base pointer highlight
* Return address highlight
* Stack pointer highlight
* Highlight-on-change for flags
* Highlight instruction pointer IFF it's in an available memory segment
### Planned
### Out of scope
* Highlight-on-taint for memory addresses
: * On hold until a better taint analysis solution exists. Likely this will involve writing  a custom solution on top of the LLIL emulator.
* Stack Variables
: * Binja doesn't make it easy to figure out where a variable lives in memory or how big it is - yet. May change as the type system advances.

## Initial Project Proposal
### What is being looked at?
This project aims to create a series of plugins for the [Binary Ninja](https://binary.ninja/) reverse engineering platform that will make it easier for students to learn how binaries work. Notable tools could include a visual debugger and a live memory viewer. The closest analogy would be an attempt to recreate the [microcorruption CTF](https://microcorruption.com/) interface developed by Matasano, but using tools that run outside of a browser and that can operate on a wider variety of binaries. The final goal would be the establishment of an open source project that would make these tools readily available to students and allow for long term maintenance and updates.

### Why is this cool and who will care?
Reverse engineering binaries will likely continue to be a commercially marketable skill for some time. However, even with the abundance of readily available training materials, it remains a difficult skill to learn. Many students have expressed frustration with the amount of knowledge required to make even modest progress on simple binaries.

Binary Ninja is a reverse engineering platform in competition with tools such as IDA Pro and Hopper. It is often marketed to students due to its relatively low cost, clean interface, and ease of use. However, it has yet to gain significant professional adoption due to a lack of a few premium features, most notably a decompiler.

This project aims to attack the first problem by developing tools that will make it easier for students to understand what a given binary does. Binary Ninja already provides useful annotations at the level of individual instructions, but further improvements could be made by adding dynamic analysis capabilities, better visualizations, and explanations of some multi-instruction operations. A well-maintained open source project containing plugins that implement the features above and perhaps a few sample binaries could become as much of a staple for beginning hackers as microcorruption has been.

### Who will be doing the research?
[[User:Eric Hennenfent]]

### What expenses will there be, and what is the estimated total?
Binary Ninja offers [three classes of license](https://binary.ninja/purchase/). While the project will target the student version of the software, it will likely be necessary to obtain a $400 commercial license, as this license unlocks additional features that could simplify development and avoids any potential legal issues that could arise from a corporate entity like NCC purchasing a student software license.

**Total: US $400**

### Will a white paper be produced?  When?
An in-depth technical paper will likely be unnecessary. A fairly detailed blog post providing descriptions of the tools, instructions on how students can use them for assistance while learning about reverse engineering, and a statement of NCC's involvement of the project would likely be sufficient to provide publicity for the project, leading towards adoption by students.

### Will a tool be produced?  When?  Please describe it.
The first tools produced by this project will likely focus on providing a more visual experience for students. The interface for Microcorruption is a good example: it includes a live view of the program memory and register state, complete with highlighting. While microcorruption shows the entirety of the memory, this could likely be made even more useful for beginners by highlighting individual stack frames and the return addresses of different functions. Microcorruption also provides a live debugger, which Binary Ninja does not currently provide natively. However, an MIT-licensed [plugin](https://github.com/snare/binjatron) exists to provide [Voltron](https://github.com/snare/voltron) integration, and a number of Python symbolic execution tools (such as [angr](https://github.com/angr) and [manticore](https://github.com/trailofbits/manticore)) exist, all of which could be used to build this feature.

### Additional Comments:
Binary Ninja is produced and maintained by [Vector 35 LLC](https://vector35.com/). They have [rather restrictive requirements](https://binary.ninja/cla.pdf) regarding contribution to their code. However, their [FAQ](https://binary.ninja/faq/) states that they welcome the development of independent plugins using their MIT-licensed API, which does not require signing over exclusive control of the code to Vector 35. It seems like there should be no issues developing an independently maintained repository of plugins that integrate tightly with the API, but someone with legal/OSS expertise may wish to look this over.
