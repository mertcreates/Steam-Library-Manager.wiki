**Table of Contents**
- [What is SLM used for?](#what-is-slm-used-for)
- [What SLM can do for me?](#what-slm-can-do-for-me)
- [Where can i get SLM from?](#where-can-i-get-slm-from-do-i-have-to-compile-it-myself)
- [Do i have to pay for SLM?](#do-i-have-to-pay-for-slm)
- [Can SLM contain a bug?](#can-slm-contain-a-bug)
- [I have a different question!](#i-have-a-different-question)

FAQ
===================
### What is SLM used for?
SLM is a tool created to help you with managing Steam libraries. SLM lets you easily copy, move or backup your games between Steam and SLM (backup) libraries.

### What SLM can do for me?
Main reason for SLM coded is moving your apps between libraries. SLM also moves partial downloads *(/downloading/ folder)* and workshop files for you. You can queue up the apps you want to move and leave it alone. You won't be bothered unless you have asked to, or tasks are done. You can also compress apps instead of moving to save some space, no special compress method used. Can be easily reached and edited without SLM.

SLM also supports a few things in context menu of apps like '*Subscribed Workshop Items*' which takes your SteamID64 (*which is public*) from *config.vdf* and opens Subscribed Workshop Items for selected apps, sorted by last updated. Won't you need that? Just simply remove or deactivate it from Settings tab, it won't bother you anymore in context menu.

### Where can i get SLM from? Do i have to compile it myself?
You can get the compiled binaries under [*releases*](https://github.com/RevoLand/Steam-Library-Manager/releases) section of GitHub. You can also get the 'latest' binary under *Binaries* folder in source tree, the binary file under that path should be up-to-date with latest commit.

If you have security concerns or want to do changes to SLM, there is completely no extra needing anything else than [Visual Studio](https://www.visualstudio.com/tr/vs/visual-studio-2017-rc/) *(which is mandatory for C#)*. As soon as you get VS, you can start working on SLM!

### Do i have to pay for SLM?
Nope, not at all. *(Donations are welcome though)* SLM is completely free and even better; completely open-source, licensed with [MIT license](https://en.wikipedia.org/wiki/MIT_License). Nothing but love is needed for SLM.

### Can SLM contain a bug?
Yes *(but it shouldn't!)*, SLM might give hiccups at some point. If you contact with me or drop an Issue on GitHub, it should be fixed asap.
Luckily Task Manager *(which is used to move apps between libraries)* is running on a different thread. If any kind of exception happens during app movement, your old files won't be removed no matter what you've picked as option. Unlike [*Humans*](http://www.imdb.com/title/tt4122068/) or [*Westworld*](http://www.imdb.com/title/tt0475784/), SLM ***does not*** have any kind of AI to take control over and remove your files.

Short of it no matter what your files should be safe. Just contact me out *(highly appreciated)* with the exception you have received and should be fixed asap!


### I have a different question!
Sure, just contact me over [Steam](https://steamcommunity.com/id/RevoLand/), [Reddit](https://www.reddit.com/user/RevoLand/) or Skype *(revolutionland)* and i will respond to your question asap.