01/23/19

Hello Y'all! I'm back to working on Mango. I now have some actual plans to work on, however, my laptop is still broken and I have POD to work on. POD is the VR game I'm making for class, and it's taking up most of my time, but hey it means I'm finally learning C#. Anyway, construction on Mango will resume shortly. Just wanted to check in since I haven't since last year :p

12/17/18

Progress is coming along with mangoconfig, but my laptop's charger has died so now I have much less opportunity to code. That said, I'm still working on it, and some other things. Some problems have arisen in the Linux side of development, so I'm working on fixing them. Until then, stay tuned :)
12/10/18

Finally, mangoconfig has a use! Still working on allowing changes within Mango, but just wanted to get this update out so mangoconfig has a use. Very early alpha, allow me some time to improve it.

11/22/18

Hello! I'm back to developing. It's been a busy couple of weeks and I haven't really found the time nor the motivation to code much into mango, but now I'm back, and there's plenty of work to be done. Will be implementing small changes and fixes for now until I can start work on the big stuff, like adding to $PATH, mangoscripts and python script launching. More to come!

10/31/18

Adding Linux support as we speak. I mean, making Linux work. It works to some extent on Ubuntu Trusty, currently patching all the problems I can with Debian, which should theoretically iron out the bugs in Ubuntu too. More to come.

++ 2 hours

Linux updates have been pushed, they all work fine, theoretically. I haven't had a chance to test on Windows yet, so hopefully, I haven't made mango unusable on Windows while allowing Linux to work. Cross OS support is difficult, cut me some slack

10/21/18

Today I discovered how bad mangocore actually is at doing its job. Sure, it does it, but it's trash. A huge overhaul has been made, hopefully, it helps fix a few errors with directory changes. Also, I think it reduces the size of the file a bit but don't quote me on that one.

Also, I added a little thing to the append function that prints "Modified with Mango" when you start any file that has been modified. Plug myself much. That'll be something you can change with the configuration file when I get around to making that a reality. 

10/18/18

Hello all, still working on mango, I just have some schoolwork to complete for now, so updates may slow slightly. Feel free to dump any issues because I'll get right on them if any appear, but general updates may be a little slower now :)

10/16/18

Why does this repository have over 2,000,000 additions and deletions, you might be asking? That is down to the fact that I accidentally pushed my entire working directory to GitHub, which included every file in Mango ever made, everything that PyGame comes with like 3 times over, and Pycryptodomex countless times. I then had to hurriedly delete all of these, so that accounted for just over 4,000,000 total changes. Oops.

10/15/18

Recent testing has proved that Mango doesn't really work with Python 3.4 and most likely below. This is caused by some problems with directory variables, and they're being worked on. 

Direct terminal input is now available!

Beware of entering incorrect directories - Mango is now configured to delete targets much more aggressively. While it shouldn't affect any of your files, be warned that anything in _any_ output_temp or output_final will be completely removed. 
