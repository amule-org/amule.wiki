# Introduction

Well, not hard to guess, this is about backtraces.

Usually, it should not be necessary for the normal user to do this. However, we might have a bad day and release a somewhat buggy version or you are running [SVN](http://subversion.tigris.org/) which can also be unstable sometimes. This is where the backtraces come in: if [aMule](https://wiki.amule.org/wiki/AMule) crashes, and you get an "OOPS - aMule crashed" and so on, we'd like to know. The backtrace [aMule](https://wiki.amule.org/wiki/AMule) provides is not always very usefull as it contains little information, but, as usual, there's a better way: A *real* backtrace.

# The GNU Debugger

First of all, you need the [GNU Debugger](http://www.gnu.org/software/gdb/gdb.html) installed. It's called gdb and you could check for that by typing which gdb in a console window. You should see something like this:

$ which gdb
/usr/bin/gdb
If you don't have [GDB](http://www.gnu.org/software/gdb/gdb.html) installed, you will get a message like this:

$ which gdb
which: no gdb in (/bin:/usr/bin:[etc])
If that is the case, the [GNU Debugger](http://www.gnu.org/software/gdb/gdb.html) is most likely not installed on your system and you should install it before you proceed.

If your OS is [Gentoo Linux](http://www.gentoo.org/) you have just to type this:

\# emerge -av gdb

# Compiling [aMule](https://wiki.amule.org/wiki/AMule)

Then, compile [aMule](https://wiki.amule.org/wiki/AMule) with debugging information:

$ ./configure --enable-debug --disable-optimize --prefix=/where/to/install/aMule
$ make
$ make install
If you do not want to overwrite you old copy of [aMule](https://wiki.amule.org/wiki/AMule), simply do this instead:

$ ./configure --enable-debug --disable-optimize
$ make
[aMule](https://wiki.amule.org/wiki/AMule) can then be run by going into the dir src and typing ./amule

If you are unable or unwilling to recompile, or are running a RPM version, proceed anyway, but be aware that backtraces from debugging enabled builds are much more useful to us.

## On Gentoo
You must follow [How to get meaningful backtraces in Gentoo](http://www.gentoo.org/proj/en/qa/backtraces.xml).

In short, most gentoo users want to edit /etc/make.conf, add -ggdb into their CFLAGS and

FEATURES="splitdebug"
Those are needed by gdb in order to find the debug symbols. Emerge amule as usual with

USE="debug" emerge amule
If you don't use USE="debug", you will get a little bit less information from gdb, so it is better to use it. After merging amule, you can safely remove -ggdb and splitdebug from /etc/make.conf.

# Create a backtrace

Now create in your home directory the file .gdbinit and put these lines into it (or you can type them in at the (gdb) prompt later):

ha SIGPIPE nostop noprint pass
ha SIG32 nostop noprint pass
ha SIG33 nostop noprint pass
ha SIG34 nostop noprint pass
For those who want to know the meaning of the previous lines: the first one avoid [GDB](http://www.gnu.org/software/gdb/gdb.html) stopping at broken pipes; the second one avoid [GDB](http://www.gnu.org/software/gdb/gdb.html) stopping at new thread.

To create a backtrace, open a console and do the following:

$ gdb /where/to/install/aMule/bin/amule
(gdb) run
Now use [aMule](https://wiki.amule.org/wiki/AMule) normally until it crashes. If it crashes do the following:

(gdb) bt
(gdb) bt full
(gdb) thread apply all bt
Post the output of the last three commands in the [backtraces forum](http://forum.amule.org/index.php?board=33.0) with some additional comment about the circumstances the segfault happened and what [aMule](https://wiki.amule.org/wiki/AMule) version you used (or checkout time for [CVS](http://www.gnu.org/software/cvs)).

# The core file

If your [aMule](https://wiki.amule.org/wiki/AMule) executable has been compiled with debug information (--enable-debug configure flag), but you were not running it from within [GDB](http://www.gnu.org/software/gdb/gdb.html), there is still a way to generate a backtrace, if your system was configured to generate core files.

Core files are the full memory image of a process that crashed. Your session must be properly configured, so that the system generates core files. Add the following command to ~/.bashrc:

ulimit -c unlimited

Now, when a program crashes, suppose it generate the file core.1234 (this name can be different, but usually will start with 'core') you can enter [GDB](http://www.gnu.org/software/gdb/gdb.html) like that:

$ gdb --core=/path/to/amule /path/to/core/file/core.1234

REMARK: $ gdb /path/to/amule --core=/path/to/core/file/core.<pid>

and then proceed as in the last session and issue 'bt' and 'bt full'.

So, that's it, have fun with [aMule](https://wiki.amule.org/wiki/AMule)

Greetings, [Citroklar](https://wiki.amule.org/wiki/User:Citroklar) & [Phoenix](https://wiki.amule.org/wiki/User:Phoenix)

(Most of the above shamelessly stolen from pure_ascii's post in backtraces forum, thanks, pure!)

Please read [this](https://wiki.amule.org/wiki/Using_gdb_and_valgrind) to learn more about [GDB](http://www.gnu.org/software/gdb/gdb.html) and [Valgrind](http://valgrind.kde.org/).

# General pitfalls and caveats

-fomit-frame-pointer
On x86 platforms the -fomit-frame-pointer compiler flag usually results in an extra free register to use, but unfortunately it most likely causes gdb to be unable to parse the resulting executable. Check your CFLAGS and CXXFLAGS variables.
-fPIE
If you use the -fPIE compiler flag to compile aMule, you must use -nopie for the linking stage: add -nopie to your LDFLAGS.
Stripping binaries
You must not strip the binaries (remove debug info), if you want to create a backtrace. The make process does not automatically strip the binaries, except for the install-strip target. Do not use it.
The GNU linker (ld) is capable of automatically stripping the binaries, if the -s or -S flag is passed to it. This is usually passed via LDFLAGS as -Wl,-s or -Wl,-S. Please check that you don't use any of them.

# Examples

#0  0x000000000057b790 in ?? ()
#1  0x000000000051e66b in ?? ()
#2  0x000000000051edb6 in ?? ()
...
This is an exmple of an unuseful backtrace. It doesn't show where the error happened and what went wrong. If your backtrace looks like this, it is pretty unuseful for us. This backtrace is either created from a binary without debug information (stripped), or gdb was unable to parse it (see above section).

#0  0x1003f604 in CUpDownClient::ClearDownloadBlockRequests ()
#1  0x10044978 in CUpDownClient::Disconnected ()
#2  0x1004d958 in CClientList::ProcessDirectCallbackList ()
...
Now this is better, but still not enough. We now have global symbols, so we can see which function called which. But this still lacks line number and local symbol information, making it really hard to find the cause of the crash.

#0  0x000000000046fcab in CUpDownClient::ClearDownloadBlockRequests (this=0x45bf9e0) at BaseClient.cpp:1175
#1  0x00000000004d1480 in CUpDownClient::SetDownloadState (this=0x45bf9e0, byNewState=1 '\001') at DownloadClient.cpp:541
#2  0x00000000004703bd in CUpDownClient::Disconnected (this=0x45bf9e0, strReason=@0x7ffffc74e2b0, bFromSocket=false) at BaseClient.cpp:1239
...
Well, this is what I call a useful backtrace. It has both global and local symbols and line numbers. Now we can see the program state as it was at the time of the crash, and can possibly "easily" identify, what went wrong.

# Backtraces in Fedora : Using ABRT

Fedora includes an "Automatic Bug Reporting Tool" which helps in creating backtraces.

ABRT can be used to provide useful amule backtraces on the following conditions:

you are running Fedora 14 or newer
amule is installed from rpmfusion, or you have compiled yourself amule with debug information (see above), using Fedora wxGTK libraries
for self-made amule binaries you have configured "OpenGPGCheck = no" in /etc/abrt/abrt.conf

Please use the "Local GNU Debugger" as analyzer choice, and the "Logger" facility to create a backtrace report in a file you can send to the aMule team.

You can find information on ABRT usage at the following link:

[ABRT Basic functionality](https://fedorahosted.org/abrt/wiki/AbrtBasicFunctionality)

# Links

[How to get meaningful backtraces in Gentoo](http://www.gentoo.org/proj/en/qa/backtraces.xml)