<h2>How to Build MS-DOS</h2>
				
<p><a target="_self" href="https://computerhistory.org/blog/microsoft-ms-dos-early-source-code/" data-test-app-aware-link="">MS-DOS Source</a></p>
<p>MS-DOS 1.25 was published on GitHub MS-DOS 1.25 was completely written in 8086 assembly so it needs to be assembled using an assembler (MASM and SCP 8086 Assembler). The object file(s) produced by MASM will then be linked to produce an executable which will then be converted to a raw binary executable (.COM). The .HEX files produced by SCP 8086 Assembler will be converted directly to raw .COM files using the HEX2BIN utility.</p>
<p>2. How to Make DOS?</p>

<p>This is as hard as the source code for the DOS BIOS (IO.SYS) was designed for Virtual Box and is not PC-compatible. Theoretically, the compiled binaries should work on Virtual Box but using the source code release by Microsoft alone will not produce a valid bootable disk as no source code for the boot sector is given. I do have access to the source code of the boot sector but as a result of Microsoft not releasing it publicly, I will not share it. This basically means with only the source code published by Microsoft, it is impossible to produce a working copy of MS-DOS 1.25.</p>
<p>3. What is Required</p>

<p>The following is required for compiling MS-DOS 1.25:</p>
<ul>
   <li> Microsoft Macro Assembler (MASM)</li>
   <li> Microsoft 8086 Object Linker (LINK)</li>
   <li> EXE to Binary Conversion Utility (EXE2BIN)</li>
   <li> Seattle Computer Products 8086 Assembler (ASM)</li>
   <li> HEX to Binary Conversion Utility (HEX2BIN)</li>
   <li> A copy of the MS-DOS 1.25 source code</li>
</ul>
<p>4. Details</p>

<p>The files STDDOS.ASM and MSDOS.ASM can be assembled to produce the DOS kernel and they are MASM compatible. All switches are set in the file STDDOS.ASM. MSVER generates binaries for MS-DOS with Microsoft copyright strings, IBM produces IBM PC-DOS binaries with IBM copyright strings. There is no need to change HIMEM and DSKTEST unless you want to experiment more with it.</p>

<p>COMMAND.ASM can be assembled using MASM to produce the command interpreter for MS-DOS. Just like the DOS kernel, you may use switches to produce both MS-DOS and IBM PC-DOS binaries. The HIMEM switch is also present.</p>

<p>ASM.ASM, HEX2BIN.ASM, IO.ASM and TRANS.ASM were written by SCP and must be assembled using their own assembler. IO.ASM have switches to configure the floppy disk controller and the Cromemco 4FDC is currently supported by The SIMH Altair 8800 Z80 simulator.</p>
<p>5. Compile It</p>

<p>Now, we are ready to compile MS-DOS 1.25 for the first time! If you are experienced in assembly, used those assemblers and tools listed above, then you should be able to get everything done by yourself. For those unable to assemble it on their own, my build disk will save your time.</p>

<p>Here is how to build MS-DOS 1.25 with the build disk:

<p>Download the build disk. Create a new virtual machine using your favorite emulator or hypervisor. Add a floppy drive, load the build disk. Start the virtual machine (it should boot from the build disk). Check the filenames using the DIR command and it should return: Type in MK <FILENAME> to assemble that particular component or MK ALL to assemble everything. Once you have everything assembled, type in DIR *.COM and DIR *.SYS to see the executable produced, it should be similar to:You have done it! You can now copy those executable to another disk or extract them or run them!</p>

<h2>Install on Windows 3.5 Advanced Server, in a Virtual Machine.</h2>

<p>Building</p>

<p>For first, make sure that you're meeting following requirements</p>

<p>A virtual machine with Windows 2000 or older OS (up to NT 3.1) At least 15 GB of free space A bit of patience.</p>
<p><a href="https://winworldpc.com/product/windows-sdk-ddk/nt-3x">Windows 3.5 SDK</a>	
<p><a href="https://winworldpc.com/product/windows-sdk-ddk/nt-3x">Windows 3.51 DDK</a>	
<p><a href="https://winworldpc.com/product/visual-c/2x">Visual C/C++ 2.x with upgrades</a>

<p>Then do the following steps:</p>

<p>Download the NT 3.5's source code and extract it into C:\NT. Otherwise it will won't binplace items and cause some errors. Download the patches with this link: <a href="https://drive.google.com/file/d/19FJj26Scdz3I3hx6mms7rBYNROX9UvKs/view?usp=drive_link">3.5 Patch Files</a> and extract the NT folder onto the source code folder. Click Yes and replace all files.

Open Command Prompt, switch to the C:\NT and write attrib -r -h * /s /d for removing attributes. If you're on Windows XP and newer, just uncheck "Read-only" for folder.Then write public\tools\razzle If it will ask for a file placing, choose "F". It copies a file from ntx86bld folder.

You're done!</p>

<p>Note that installations of Visual Studio are NOT recommended, because they will cause build problems.</p>

<p>Razzle was edited for supporting any users. Before that Razzle supported only pre-defined users on DEVELOPR folder (ntx86bld, alphachk and so on). Also added OAK\I386 into Path.
    Most of tools need for compilation were compiled with help of NT 3.5 612 build's SDK tools and NT 3.51's DDK tools. The compilated files were replaced the temporary ones.
    Some headers were partially fixed, need for compilation. In result, most of components are starting to compile.
    Fixed the encryption files issue, by porting them from OpenNT source code. Only missing encryption is CBC, but it compiles without that.</p>

<p>Current Issues</p>

<p>At this moment, not all components of WINDOWS folder can be compiled. The wingdip.h file should be replaced and/or fixed with working one.
When compiling WINDBG folder, it pops up an error of undefined function export.
Some folders, containing custom compilers (for example ` CL.exe for DOS) cannot be compiled with main compiler.</p>

<p>In Public->TOOLS->RAZZLE.CMD</p>

<p>In Developer->NTX86BLD->SETENV.CMD</p>

<p>Run NTX86BLD.CMD</p>

<pre>set the _NTDRIVE and the apporiate paths</pre>

<pre>D:\NT-782\NT\private\bldtools\buildall.cmd B1</pre>

<p>If you want to build a IDW release execute the following</p>

<pre>D:\NT-782\NT\private\bldtools\idwrelease.cmd built;nonbuilt</pre>

<h2>Internal Developer Server or Workstation for Windows NT 4.0</h2>

<p>Install on Windows NT 4.0, Back Office Suite or 2003 in a Virtual Machine.</p>

<pre>Install the Windows NT 4.0 DDK. You may have to look for a IDW DDK RC Release.</pre>

<pre>Install the Windows NT 4.0 SDK.</pre>

<pre>Install Visual C++ 4.0 w/ MFC Migration Kit.,</pre>

<pre>Copy the DDK, MSTOOLS, and MSDEV directory's to the build drive.</pre>

<pre>Use the CAB SDK to make a cabinet file of the Leaked ZIP to make a CD+R of the Cabinet. 
If you are using NT 4.0 use expand.exe to extract the NT source to its location.</pre> 

<pre>Extract the NT.CAB or cabinet file containing full Windows NT 4.0 source in it.</pre>

<pre>Place the NT Root in the root SDK Directory.</pre>

<pre>Install the Windows NT 4.0 DDK.</pre>

<pre>Install the Windows NT 4.0 SDK.</pre>

<pre>Install Visual C++ 4.0 w/ MFC MIgration Kit.</pre>

<pre>Copy the MSDEV, DDK, And PlatformSDK directory's to the Build drive and rename the DDK to 'IDWNT4' </pre>

<pre>set Path=D:\NT40\MSDEV\bin;D:\NT40\IDWNT4\bin;%path%</pre>

<pre>set Lib=D:\NT40\MSDEV\lib;D:\NT40\MSTOOLS\lib;%lib%</pre>

<pre>set Include=D:\NT40\MSDEV\include;D:\NT40\NT\public\sdk\inc;D:\NT40\NT\private\inc;%include%</pre>

<pre>cd D:\NT40\MSTOOLS\</pre>

<pre>edit VCVARS32 to set MSDevDir=D:\NT40\MSDEV set vcsource=D:\NT40\MSDEV</pre>
									
<pre>run SETENV D:\NT40\MSTOOLS D:\NT40\MSDEV\BIN</pre>

<pre>cd D:\NT40\IDWNT4\bin</pre>

<pre>run D:\NT40\IDWNT4\bin\setenv.bat D:\NT40\IDWNT4</pre>

<pre>build -cz to build the DDK</pre>

<pre>run razzle.cmd with the 'main' 'hotfix_checked' or 'hotfix_free' argument</pre> 

<pre>In razzle set the _NTDRIVE and the apporiate paths</pre>

<pre>You can build just a section of NT using B1, B2 or B3 on the command line.
B1 builds from NT\Private.  B2 builds SDKTools and Utils.B3 builds
Setup, Posix, MVDM, WinDbg, and OS2. </pre>

<pre>D:\NT40\NT\private\bldtools\buildall.cmd B1</pre>															
<h2>Internal Developer Server or Workstation for Windows Server 2000/2003</h2>

<p>You need a 600 gigabyte virtual machine to complete this tutorial. Windows 10 Enterprise LTSC 2019. In support until 2029, please check product lifecycle. You need to Use Hyper-V as of Windows 11 24H2.</p>
<p>I'm still reading all on the XP/2003 Batch files for all the shares and source depot views. You need Partition Magic for XP from Win World or make you two partitions a build drive and your C Drive at the beginning of Setup on XP/2003.</p>
<p>The Original Code Center Premium Site had a Site had a Source Directory. Put your Windows SDK's, DDK's, OPK's, AIK's in eack corresponding version from Windows 1.0 to 2022. Or until Microsoft awards me a MVP for Building XP/2003. There will be post on Microsoft's Code View and pages on disclosures.</p>        <p>In Windows 11 edit Razzle do not install the URT</p>

<pre>set PROCESSOR_ARCHITECTURE=x86</pre>

<h2>Microsoft UNIX Code Migration Guide</h2>
<p>Set your 'Home' path in Computer Management, Users->Administrator->Profile 'Home Path' and set the directory of the SFU or SUA home directory create a home and username directory.</p>

<a href="http://www.netbsd.org/docs/software/packages.html">NetBSD pkgsrc</a>
<a href="https://www.netbsd.org/docs/pkgsrc/using.html">Using pkgsrc</a>
<p>Pay close attention to the fetching distfiles headline/anchor ftp if you wish. Please donate the netbsd.</p>

<p>NetBSD supports Microsoft Windows Interix as of 2004</p>

<p>In the SUA documentation it does say MSDEV or VC98 in it use Visual Studio 4.0 or 6.0 with SUA or SFU 3.5.</p>

<p>The configure line for interix is as follows:</p>

<pre>./configure --prefix=/usr/local --target=i586-pc-interix</pre>

<p>Please read the INSTALL file of each project for full directions.</p>
<p>Building FreeBSD on Cygwin involves cross-compiling, as Cygwin acts as a POSIX emulation layer on Windows, not a native BSD environment. This requires configuring the build toolchain, using make.py or standard make with target architecture flags (TARGET/TARGET_ARCH), and ensuring necessary developer tools are installed within Cygwin.</p>
<ul>
<li>Key Steps for Building FreeBSD on Cygwin:</li>
<li>Prepare Environment: Install Cygwin with essential build tools: git, make, gcc-core, gcc-g++, binutils, and python3.</li>
<li>Obtain Source: Clone the FreeBSD source repository (e.g., stable/14) using Git.</li>
<li>Cross-Build Structure: Use tools/build/make.py or set TARGET (e.g., amd64) and TARGET_ARCH (e.g., amd64) environment variables.</li>
<li>Toolchain: Utilize the in-tree LLVM/Clang by passing --bootstrap-toolchain to tools/build/make.py for a more reliable build compared to external GCC.
<li>Build Process: Run make buildworld and make buildkernel within the Cygwin terminal.</li>
</ul>
Important Considerations:
<ul>
<li>Performance: Building on Cygwin can be slower than native FreeBSD.</li>
<li>Alternatives: Using a virtual machine running FreeBSD directly is generally recommended for building FreeBSD to avoid compatibility issues.</li>
<li>Toolchains: While you can use external GCC, it is often more complex, requiring specific cross-toolchain setup.</li>
</ul>
For detailed steps, referring to the BuildingOnNonFreeBSD wiki is crucial
</p>

<pre>export XCC=x86_64-w64-mingw32 XCXX=x86_64-w64-mingw32 XCPP=x86_64-w64-mingw32 XLD=x86_64-w64-mingw32</pre>

<pre>MAKEOBJDIRPREFIX=/usr/obj ./tools/build/make.py --cross-toolchain=gcc-core -DWITH_FOO TARGET=amd64 TARGET_ARCH=amd64</pre>

<p><a href="https://www.opengroup.org/openbrand/register/">Registered UNIX Products</a></p>

<p><a href="https://archive.org/details/cdrom-4.4-bsdlite-2.0">FreeBSD Lite 1995</a></p>

<p>The following was taken from my 2005 MSDN Library</p>

<h2>Building on Microsoft Windows 2000</h2>
<p>If you using Windows 2000 you need to set the USEUNSUPPORTEDOS=2195 for Windows 2000 SP4 and then run razzle</p>
<pre>
@rem
@rem the script engines write some keys that cause signing errors during postbuild
@rem unless they're whacked.  Just do it here if the build # is between 2410 and 2480.
@rem
for /f "tokens=3 delims=.]" %%i in ('ver') do set OS_BUILDNUMBER=%%i
@rem Previous line doesn't work on NT4.  [Some ancient build machines still use NT4.]
if "%OS_BUILDNUMBER%" == "" set OS_BUILDNUMBER=1381

if %OS_BUILDNUMBER% GEQ 2410 (
    if %OS_BUILDNUMBER% LEQ 2480 (
        regini %RazzleToolPath%\delsip.ini
    )
)
</pre>
<p><a href="https://archive.org/details/windows-whistler-collection">The Whilster Build Collection</a></p>

<p>The Windows 2000 source code contains .eml files which might be patches using source depot or git am to apply the patch.</p>

<p>Extract the build collection to the 'Dbg' and 'retail' shares of the build server. Checked is debug and free is retail. And organize the build numbers in alpha numeric order or major and minor versioning.</p>

<p>To build the Operating System you first must install the DDK to make sure the NTMAKEENV environment vartible is set. Or set it yourself.</p>

<p>Before you run razzle decide if you want a managed or unmanged environment. By defualt it is managed and and it does use the Just In Time Compiler or prejit the environment. We'll get into the Shared Source Common Langauge Infustructure.</p>

<p>The following sets the unmangaed environment. You might want to make a standard URT. The .NET Framework is also called COM+</p>

<pre>razzle no_urt offline</pre>

<pre>@if "%_echo%"=="" echo off
set URTBASE=%RazzleToolPath%\%PROCESSOR_ARCHITECTURE%\managed
set COMPLUS_InstallRoot=%URTBASE%\urt

set COMPLUS_MAJORVERSION=v1.0
set URT_VERSION=3705
set COMPLUS_VERSION=%COMPLUS_MAJORVERSION%.%URT_VERSION%
call :InstallUrt</pre>

<p>You might want to build the 'buildnum' sdk tool to determine the build version</p> 

<p>After further research you can build Windows from this source code from Windows NT 4.0 build number 1381 Up to the first Longhorn build 3683. Please read razzle.cmd but do not edit it, edit your developer->setenv.cmd after you run razzle.</p>

<p>In developer->setenv.cmd you may wish to start with he Windows Research Kernel and build up the IDW or SDK in SDKTOOLS make sure to port UNIX programs to Win32 or MFC or another Microsoft framework and rename it.</p>

<pre>set BUILD_PRODUCT_VER=5.0.2195 for Windows 2000 RTM in ntenv.cmd look for common.ver the build tools use the common.ver product_verion_str to set the properties for the application.</pre>  

<p>The Offical Build Number of the XP/2003 leak or SSILP if the truth be known; source is 5.1.2535.0 is revision 6000 the same as the 2009 Embedded RTM.</p>

<p>This revision does not come with sdinit.cmd the source depot initialization script, so therefore source depot might not be functional. You may read razzle.cmd for further details.</p>

<p>You might also need Cygnus-2.7.2-970404 for XP/2003</p>

<p>You might want to cache sourceware.org and have a cache or Code Plex from the internet archive.</p>

<p>Go to Active State and my buy Perl 5.28 installer for enterprise.</p>

<h2>Setting up Windows Server 2003</h2>

<p>If you need to use 'expand /r' to X:\ENGLISH\WIN2003\ENT\I386\* D:\binaries.x86fre from a retail DVD.</p>

<ul>
<li><a href="https://web.archive.org/web/20110527022943/http://www.microsoft.com/resources/sharedsource/windowsacademic/default.mspx">Microsoft Acedemic Program</a></li>
<li><a href="https://docs.oracle.com/cd/E19957-01/819-5134/osp-win-setup/index.html">Setting Up a Windows Remote Installation Services Server</a></li>
<li><a href="https://en.wikipedia.org/wiki/Remote_Installation_Services">Remote Installation Services</a></li>
<p>Make a Boot Floppy and build Goliath</p>
<li><a href="../pdf/Microsoft/goliath.pdf">Building Goliath</a></li>
<li><a href="https://winworldpc.com/product/turbo-assembler/5x">Borland Turbo Assembler</a></li>
<li>coming soon....</li>
</ul>
<h2>Setting up the folder shares</h2>
<p>depot,fxdev,retail,vsbuilt,symbols,vs,debug,xpclient,sdkdrop</p>
<h2>Setting up VSBUILT</h2>

<p>Use my 2000 Lab03_n as a buffer lab as a XP/2003 guide</p>

<p>In the root of %NTROOT% make a 'vsbuilt' directory and copy every VC or Visual C/C++ Tools directory to 'VSBuilt' with the coresponding 'PlatformSDK' in the same ex. 'Vc7' directory for each version of Visual C/C++ 4.0-2008
You may search the revision for a directory called 'crts' and use windiff or sdkdiff and put together a nice C Runtime from the revision. Compare it to the 2003 VC++ RTM In the 'crts' directory you can study algorithms like heap sort and standard input and output. The revision is just a build, the 2003 VC++ CRT RTM is more recent and the 2002 VC++ RTM is too old. All of the files are in the build you just have to put together a SDK, DDK, Ifskit, and VC drop.
The 'lib' files are in the 'NT' public sdk and ddk directories.</p>

<p>Make a 'ntbld' virual directory for the NT directory, in Internet Information Services or IIS with is a 80's freeware project for virual browsing and source depot.</p>

<p>You might be missing four $ files the 'checkclr.c', 'nochkclr.c' and 2 printer files. You might want to hook up your professors printer on UNIX/LINUX per Donald Knuth. These files are only in the RTM Gold Visual Studio master. There should be no copying from the RTM files only copy to 'VSBuilt' from the NT Directory or revsion. and maybe make a Vc7b directory. If you have betas of Visual Studio 2002 make a beta drop, just be careful not to make incomaptable versions.</p>

<p>sdkdiff is in the Begin directory of the Platform SDK Samples and windiff is in SDKTools use build utility to built windiff and the vsvar32.bat to set the VC Tools and use namke to build sdkdiff and your off and running. Vc7 (2002 Platform SDK) Vc8 (2005 Platform SDK).</p>

<p>The point being the Samples are a good spring board on learning Windows Technologies to Build Windows in your career.</p> 

<ul>
<li>Change the 127.0.0.1 localhost to 127.0.0.1 sourcedepot the the machines host file.</li>
<li>You might want to try and use Perl ISAPI to configure the Source Depot Documentation in the tools/x86/perl directory.</li>
<li>In the enlistment directory there are source depot templates sd.ini.txt and sdclient.ini.txt. Rename appropriately and place them in the /tools directory.</li>
<li>Copy intlview.map from the tools directory and rename it SD.MAP and place it in the NT Root or %SDXROOT%</li>
</ul> 
<p>Once you set a razzle window you can open up 'alias' and see a list of your projects and codebases and start building projects. You might was to build the ddk and sdk first.</p>
<p>The BAK series of projects is for personal NT projects the public->internal is a skeleton on the source tree made for FreeBSD 4.0, SCO sources and Longhorn or Vista Samples.</p>
<pre>set sdxroot=D:\NT</pre>
<pre>You can try to run sdx.cmd</pre>
<pre>Rename 'projects.map' in the tools directory to 'sd.map' and place in the root of the NT directory.</pre>

<pre>enlist projects ex: sdx enlist NT main com -c</pre>

<h2>Making a new Version of NT</h2>

<p>The batch file ntnewver.cmd needs to be modified to build and copy the NTOS, HALS, & SDK Tools to a private directory and built.</p> 
<pre>tools\ntnewver.cmd in a razzle window.</pre>
<p>Fix the errors in dpfiltercm.c and rebuild there should be about 200 errors.</p>
<ul>
<li>Start in the NT\sdktools\vs\enlistment directory. Read the envvs.cmd file and make a Visual Studio Drop from VSBUILT And Visual Studio 2002 or 2003 VC7</li>
<li>Start in the debuggers directory after you leave the enlistment directory there are source depot templates.</li>
</ul>

<pre>run envvs.cmd The default background is green.</pre>


<h2>Building the Windows 2003 IDW or Internal SDK, Build Tools, Debugging tools and Symbol CD</h2>
<p>To build the IDW or internal SDK follow these steps</p>
<p>CD or change directory to the %NTROOT%\sdktools. Notice the project.mk file.</p>
<p>To build indiviual tools and the IDW slowly build the zlib library first. IN the ZTOOLS directory.</p>	
<p>To build your Symbol CD do what is below Your Symbol CD Folder is in the build directory at the root</p>			
<pre>build -cz</pre>	
<pre>set OFFICAL_BUILD_MACHINE=PRIMARY</pre>	
<pre>tools\postbuildscripts\symbolcd.cmd</pre>	

<pre>Build or find xcopy and findstr from the RTM DVD and place on path</pre>
<p>Setting the Path:</p>

<pre>path %path%;D:\NT\tools\perl\bin;D:\binaries.x86fre;D:\NT\tools\sp;D:\NT\tools\x86</pre>
 
<p>Set the Signing Certificate</p>
<pre>run buildnum.exe in sdktools you may have to build it, to get the machine name and build number of the operating system.</pre>
<pre>certmgr -add D:\NT\tools\testpca.cer -r localMachine -s ca</pre>
<pre>cd D:\NT</pre>

<pre>Begin building 'Diff' in SDK tools, 'SDKdiff' and 'Windiff' to merge DDK and SDK include and lib directories.</pre>

<pre>set the date to 4/24/2000 with the daste utility as administrator.</pre>

<pre>tools\checktestroot.cmd and tools\checktestpca.cmd</pre>
<p>In your developer directory</p>
<pre>cp cue.pub cue.pri</pre>
<p>2. Setting Razzle</p>
<pre>tools\razzle free offline or tools\razzle win64 amd64 free offline    

or for checked     

tools\razzle offline or tools\razzle win64 amd64 offline

or

tools\razzle offline or tools\razzle win32 free offline

on Windows 10

</pre>

<pre>alias -f alias.sdx</pre>

<pre>\\PATSTYLESVS.main.x86.fre</pre>
<pre>\\%COMPUTERNAME%.main.x86.fre in BuildMachine.txt</pre>    
<p>We look in BuildMachines.txt for the machine name, branch, architecture,and build type. If we find a match, then we set OFFICIAL_BUILD_MACHINE to the appropriate value ("primary" or "secondary") look for the the official build machine client in sdktools->debuggers->vs->enlistment->sd.ini.txt.
</p>
<pre>tools\verifybuildmachine.cmd</pre>
<pre>perl xcopy2binplace.pl</pre>
<p>You can compile the Lab 01 down to about 8 errors the rest of the Labs and Operating System shouldn't have any errors. You should have the research kernel to muck around with also from college, 
	needing to comment out the Longhorn additions in revision 6000, files beginning with 'dp' are Longhorn files. The 'dp' files are not in the 'Longhorn' beta LDK they maybe in a IDW or internal developer workstation release if I can find one. 
	Maybe look in Embedded 2009 for supported hardware and maybe learning what PCI hardware and coding the plug n' play to support in the NT Kernel. 
	The PCI codes you can use now a days in 2024 is Linux and you might want to remove some of the cheap hardware.</p>

<h2>Lab01: Base Services</h2>
<p>Copy the base\ntos directory and all of it's files to Lab01 it might be a virtual lab in source depot and it is a physical lab.</p>
<p>CD to base\busdrv\isapnp and use the message compiler to generate 'message.h'</p>
<p>Make pcicodes.h using the message compiler too. This file goes in base\busdrv\pci</p>
<pre>build -cz </pre> 
<pre>delobj.cmd to clean the source tree</pre>	

<h2>Lab02: Networking</h2>
<p>For OS/2-based servers, the Net functions supported by Microsoft LAN Manager provided much of the functionality required for a network operating system; this functionality was missing from the local operating system. Windows NT, Windows 95, and Windows 98 have much of this network functionality built in. Therefore, some of the original Net functions are no longer supported. </p>

<p>Windows NT, Windows 95, and Windows 98 support a variety of networking functions. The set of Net functions provide additional capability not covered by other networking functions. In addition, you may use these functions to monitor and administer OS/2-based LAN Manager servers</p>

<p>Copy the NT\net directory to Lab02. The Network Stack or Lab will build without error in the Virtual Lab.You might have issues in the Physical Lab</p>		
<pre>build -cz</pre>
<pre>delobj.cmd to clean the source tree</pre>	

<h2>Lab03: Server</h2>
<p>Copy the Entire Server folder from nt5src.7z to Lab03</p>
<p>The entire Server build should build with about 20 shipping errors and take about 6 hrs for a free build and 12 hrs for a checked.</p>
<pre>build -cz</pre>
<pre>delobj.cmd to clean the source tree</pre>
<h2>Lab04: Terminal Services</h2>
<p>Copy NT\termsrv directory to Lab04. The Terminal Services Stack should build without error in the Virtual Lab. You might have issues in the Physical Lab.</p>
<pre>build -cz</pre>
<pre>delobj.cmd to clean the source tree</pre>

<h2>Lab05: The Component Object Model Stack Including the Common Language Infrastructure</h2>

<p>The Component Object Model The Component Object Model (COM) is a platform-independent, distributed, object-oriented, system for creating binary software components that can interact. COM is the foundation technology for Microsoft's OLE (compound documents), ActiveX (internet enabled components), as well as others.</p>

<p>To understand COM (and therefore all COM-based technologies), it is crucial to bear in mind that it is not an object-oriented language, but a standard. Nor does COM specify how an application should be structured. Language, structure, and implementation details are left to the application programmer. COM does specify an object model and programming requirements that enable COM objects (also called COM components, or sometimes simply objects) to interact with other objects. These objects can be within a single process, in other processes, even on remote machines. They can have been written in other languages, and may be structurally quite dissimilar. That is why COM is referred to as a binary standard - it is a standard that applies after a program has been translated to binary machine code.</p>

<p>The only language requirement for COM is that code is generated in a language that can create structures of pointers and, either explicitly or implicitly, call functions through pointers. Object-oriented languages such as C++ and Smalltalk provide programming mechanisms that simplify the implementation of COM objects, but languages such as C, Pascal, Ada, Java, and even BASIC programming environments can create and use COM objects. </p>

<p>COM defines the essential nature of a COM object. In general, a software object is made up of a set of data and the functions that manipulate the data. A COM object is one in which access to an object's data is achieved exclusively through one or more sets of related functions. These function sets are called interfaces, and the functions of an interface are called methods. Further, COM requires that the only way to gain access to the methods of an interface is through a pointer to the interface. </p>

<p>Besides specifying the basic binary object standard, COM defines certain basic interfaces that provide functions common to all COM-based technologies. It also provides a small number of API functions that all components require. COM has now expanded its scope to define how objects work together over a distributed environment, and added security features to ensure system and component integrity.</p>

<pre>However the Beta Wiki doesn't list a Lab 05 I believe it's either the SSCLI or the COM Stack. With the .NET Framework.</pre>
<pre>To build the SSCLI you need Visual Studio 2005 Professional or higher in a 2000 or 2003 Virtual Machine. And Active State 	Perl ActivePerl-5.16.3.1603-MSWin32-x86-296746.msi or ActivePerl-5.16.3.1603-MSWin32-x64-296746.msi for 64-Bit</pre>
<pre>extract the sscli20_20060311.tgz for 2.0 or 1.0 sscli_20021101.tgz sscli_ref_20021101.tgz and and Gyro Genetrics with 1.0 
	and execute env.bat at the root of the directory. To set the free or checked environment then execute buildall.cmd.</pre>
	<pre>To build the COM stack run build -cz in the root of the COM directory or lab.</pre>


<h2>Lab06: User interface</h2>
<pre>Copy NT\shell directory to Lab06. The UI Stack should build without error in the Virtual Lab.
	 You might have issues in the Physical Lab. With the GNUmakefile
</pre>
<pre>build -cz</pre>
<pre>delobj.cmd to clean the source tree</pre>

<h2>Lab07: Internet Information Services/COM+</h2>:  
<pre>Copy NT\inetsrv directory to Lab07. The IIS Stack should build without error in the Virtual Lab.
		You might have issues in the Physical Lab.
	</pre>
	<pre>build -cz</pre>
	<pre>delobj.cmd to clean the source tree</pre>

<h2>Unrazzle</h2>

<p>After building Windows you need to run the <pre>unrazzle.cmd</pre> and </pre>gacclean.cmd</pre></p>

<h2>This topic provides examples of using BinPlace from the command-line.</h2>

<p>First, you can set the root destination directory as follows:</p>

<pre>set _NTTREE=d:\ProjectRoot</pre>

<p>Then you can set the place file's path and file name in the following way:</p>

<pre>set BINPLACE_PLACEFILE=d:\mystuff\myplacefile.txt</pre>

<p>Let the contents of the file d:\mystuff\myplacefile.txt be as follows:</p>

<pre>; This is a simple place file.
commonmodule.dll   retail
application.exe    files\bin
mydriver.sys       *\drivertree
extra.cab          appendix
</pre>

<p>Now you can run BinPlace with the following command:</p>

<pre>binplace g:\somelocation\extra.cab</pre>

<p>Because extra.cab is not an executable file, BinPlace will only move it. The root destination directory is d:\projectroot. The class directory for this file is specified in the place file as appendix. The file-type subdirectory is cab (the file name extension of the file being moved). Thus, this file is copied to the location d:\projectroot\appendix\cab\extra.cab.</p>

<p>Now use BinPlace on the executable file and its symbol file. To do this, you specify the executable file name -- BinPlace will find the associated symbol file.</p>

<p>When you pass an executable file name to BinPlace, it looks for its symbol files in the same directory as the executable file. If it does not find them there, it reads the CodeView record stored in the executable file; if it finds a symbol file path in that record, it looks for symbol files in that path.</p>

<p>Note If you specify a symbol file name explicitly, BinPlace will merely move it, not process it.</p>

<pre>binplace -a -x -s d:\stripped -n g:\full g:\builddir\application.exe</pre>

<p>The executable file uses the same root destination directory as before. Its class directory is files\bin. Thus, it is placed in d:\projectroot\files\bin\application.exe.</p>

<p>The symbol file is placed in two locations. The full symbol file (including both private and public symbols) goes to g:\full\files\bin\exe\application.pdb. The stripped symbol file (containing only public symbols) goes to d:\stripped\files\bin\exe\application.pdb.</p>

<p>Now, use a similar command on commonmodule.dll:</p>

<pre>binplace -a -x -s d:\stripped -n g:\full g:\builddir\commonmodule.dll</pre>

<p>build individual projects</p>
<pre>in the directory of a makefile with build -cz</pre>
<p> or </p>
<p> build the whole operating system </p>
<pre>perl tools\timebuild.pl -NOCLEANBUILD -NOSYNC -NOSCORCH </pre>
If you want to wait 6 to 12 hours for a new clean build you'll type this:
<pre>perl tools\timebuild.pl -!NOCLEANBUILD -NOSYNC -NOSCORCH  -NOPOSTBUILD</pre>
<pre>build -cz</pre>

<p>POSTBUILD:</p>

<h2>Building the .NET Framework 1.1</h2>

<p>Open a command prompt.</p>

<p>To build the .NET Framework you need to run the post build script <pre>mknetfxcab.cmd</pre> after a complete build from a razzle window.</p>

<pre>Template for the postbuild scripts:
SD Location: %sdxroot%\tools\postbuildscripts
1 Code section description:
    PreMain  - Developer adaptable code. Use this model and add your script params
    Main     - Developer code section. This is where your work gets done.
    PostMain - Logging support code. No changes should be made here.
2 GetParams.pm - Usage
	run perl.exe GetParams.pm /? for complete usage
3 Reserved Variables -
        lang - The specified language. Defaults to USA.
        logfile - The path and filename of the logs file.
        logfile_bak - The path and filename of the logfile.
        errfile - The path and filename of the error file.
        tmpfile - The path and filename of the temp file.
        errors - The scripts errorlevel.
        script_name - The script name.
        script_args - The arguments passed to the script.
        CMD_LINE - The script name plus arguments passed to the script.
        _NTPostBld - Abstracts the language from the files path that
        postbuild operates on.
4 Reserved Subs -
        Usage - Use this sub to discribe the scripts usage.
        ValidateParams - Use this sub to verify the parameters passed to the script.
8 Do not turn echo off, copy the 3 lines from the beginning of the template
    instead.
9 Use setlocal/endlocal as in this template.
10 Have your changes reviewed by a member of the US build team (ntbusa) and
   by a member of the international build team (ntbintl).</pre>
<p>We only create boot floppy images on fre compressed i386 builds. </p>
<pre>tools\postbuildscripts\sanitycheckunicodefiles.cmd</pre>
<p>Generate the winnt32.msi for different SKUs</p>
<p>make a 'symbol' share with symbol and build subdirectories.</p>
<pre>symbolcd.cmd</pre>
<pre>setupw95.cmd</pre>
<pre>tools\postbuildscripts\winnt32msi.cmd</pre>
<pre>tools\postbuildscripts\makebuildname.cmd</pre>
<pre>tools\postbuildscripts\cdimage.cmd -d Full -C Comp -l USA your langauge codes are in codes.txt</pre>
<pre>tools\postbuildscripts\burncopy.cmd 2600 USA ....... you do need a release share which 
well cover soon. The Build number is in Buildname.txt</pre>
<pre>move delobj.cmd the the tools directory to the NT Root and clean the source tree by deleting all the object files. After the build</pre>
<p>Close Razzle Window run the VC7 vcvars32.bat from the VCBuilt share and set _NTTREE environment variable. Which is the binaries directory.</p>
<pre>path %path%;D:\binaries.x86fre\bldtools</pre>
<p>Copy the 'copyddkfiles.cmd' the the NT\base\ddk directory for the tools directory run:</p>
<pre>copyddkfiles.cmd ddk_base.ini ddk D:\NT\base</pre>
<p >It should begin to copy the ddk files you will need to edit the ddk, hal, IFS INI files to fit your kit needs.</p>
<p>You might want to learn how to make a service pack.</p>
<pre>cd to D:\NT\tools\postbuildscripts\svcpack\ and open spcab.cmd and set the FILELIST CABNAME and EVENTNAME using the gold directory
text files as a FILENAME</pre>
<p >After the build run the post build batch file in the tools directory and read the error log you shouldn't get any errors in Windows XP/2003 Professional Edition. </p>
<pre>certmgr.msc, go to Trusted Root Certification Authorities\Certificates and remove the Microsoft Test Root Authority certificate,
Sign out and Sign in again. The 'For Testing Purposes' Watermark should now be removed.</pre>
<p>It takes 6 hours to build a Free Build and 12 hrs a Checked.</p>
<p>Themes</p>
<pre>To test the defualt Visual Styles build and execute UXBUD.EXE in the shell->themes directory</pre>
<p>Build packthem, cd to the themedir and build 'mallard' read the Powerpoints use Office XP, And Adobe CS2.</p>
<p><a href="https://archive.org/details/winxp-mallard">Here's is a Mallard Screenshot</a></p>
<p>After the build the Active Directory Migration Tools and Debugging Tools should be built. After the post build very edition and every supported language should be built. In the binaries directory the usa   default build should be revision 6000 leading up to Windows Embedded 2009. After the Windows 6000 revision source build you might want to use the SLD files in the 'mantis' folder with XP embedded and make a Embedded Windows repository and engineer 2003 revision 6000 which was released in Embedded 2009. You can compile the Operating System down to about 16 errors needing to remove the Longhorn additions in revision 6000 maybe look in Embedded 2009 for supported hardware and maybe learning what PCI hardware and coding the plug n' play to support in the NT Kernel. The PCI codes you can use now a days in 2024 is Linux and you might want to remove some of the cheap hardware.</p>

<h2><a href="la/published/Runtime image.pdf">Building a Windows XP Embedded Runtime Image</a></h2>

<p>To build MSMQ in NT->inetserv->MSMQ install Visual C++ 6.0 with MSDN Library put the Build Utlity from NT->tools->x86 in the exacutables PATH in the Options tab in Visual C++ 6.0 and set NTMAKEENV in the Control Panel to the 2003 DDK Bin. The Workspace is a Visual C++ 6.0 workspace. From the CMD Prompt run 'scortch.cmd' to set %FROOT%. Please make sure the SDXROOT is set. This Workspace has more environment varables to set and Microsoft used MINGW in the building of XP not PTC. Download GetGNUWin32-Legacy-Install from Sourceforge.<p><a href="https://sourceforge.net/projects/mingw/files/OldFiles/">here</a> to build MINGW 1.0 for source.</p>

<p>The Boot Process for XP/2003 is:</p>
<p>Use Bootsect to write MBR and boot sector.</p>
<pre>bootsect /nt52. e:</pre>
<p>NTLDR, Ntdetect.com, Ntbootdd.sys, Ntoskrnl.exe, hal.dll, smss.exe, winlogon.exe, Service Contol Manager SCM</p>
<p>In a free build the kernel may not build you may have to to use the Windows Research Kernel. Microsoft does not give you the source to WinLogon even in the SSLIP. It's named Winlogon.exe.lc</p>

<p>A build lab (or simply a <strong>lab</strong>) commonly refers to a <a target="_self" href="https://betawiki.net/wiki/Microsoft_Windows" data-test-app-aware-link="">Microsoft Windows</a> source code branch. By extension, it can also refer to the team that works on this branch. </p>
<p> Microsoft has used multiple prefixes to refer to feature branches over time:</p>
  
<p><a href="https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/microsoft-public-symbols">Setting up a Public Symbol Server</a></p>

<pre>You can use the Symchk tool to check to see if the Symbol file is public or private.</pre>

<pre>symstore add /p /l /r /g http://localhost:4000/Source/Symbols/*.* /x StoreIndex /a /d symlog.log /f http://localhost:4000/Source/Symbols/*.*</pre>

<p>To get WMI support, you need at least the XP SP2 OPK CD. It has updated tools to build the source for WinPE.

If you have this OPK CD, just add /WMI to the MKIMG command.</p>

<p>To start migrating to Longhorn you need the 'Avalon' and 'Indigo' Tech Preview</p>

<h2>Building Longhorn</h2>
<p>To start building Longhorn set OS_BUILDNUMBER to 3663</p>
<p>Build Comctrl32 v6 to start out with</p>

<p><a href="https://archive.org/details/longhorn-transformation-pack">Longhorn Transformation Pack</a>

<h2>Microsoft Windows 8.0/8.1</h2>
<ul>
<li>App Compatibility and Device Compatibility</li>
<p>RFC's and Interopability</p>
<li>App Store</li>
<p>Movie Database</p>
<li>    Applications and Media Experience</li>
<p>Project MICA, Apple's Darwin, Open Solaris 2009, Solaris FOSS Program, Open Vision Platform, Singularity RDK, MOSA, Barrelfish, Ubuntu</p>
<li>    App Experience</li>
<li>    Core Experience Evolved</li>
<p>Windows Compact Embedded 3.0-2013</p>
<li>    Device Connectivity</li>
<li>    Devices & Networking Experience</li>
<li>    Ecosystem Fundamentals</li>
<p>Gasalt<p>
<li>    Engineer Desktop</li>
<p>Windows SDK's including Beta's and Release Candidates, Windows API Code Pack, Powershell, Classic Explorer</p>
<li>    Engineering System</li>
<p>Eclipse, Sharpen, Spec#, VSIP 2005, Sharpdevelop, Monodevelop, CodeJock</p>
<li>    Enterprise Networking</li>
<p>ISC</p>
<li>    Global Experience</li>
<p>Cloud Foundry, Chef, Salt Stack, Azure Training SDK, Azure SDK</p>
 <li>   Graphics Platform</li>
 <p>Image Libraries 2005, 2026</p>
 <li>   Hardware Developer Experience</li>
 <p>Windows DDKs, WDKs, LDK's </p>
 <li>   Human Interaction Platform</li>
<p>Ribbon</p>
 <li>Hyper-V</li>
 <p>Virtual Box, VMWare Open Source</p>

 <li>Phoenix Tools</li>
 <p>Plankanul, Fortran, Haskell, OCaml, C, C++, C#, Antlr, Lex, Yacc, Flex, COCO/R, Geeks Ltd, Ironclad, Iron Languages not on GitHub, Dafeny, Boogie, Phoenix SDK</p>

 <li>In Control of Your PC</li>
 <p>Git, SVN, Mercurial</p>

 <li>Kernel Platform</li>
 </p>Boo Kernel, Cosmic, Mach, OpenMach, CHESS, Windows Research Kernel, Linux Kernel, XNU, Slackware</p>

<li>    Licensing and Deployment</li>

 <li>Media Platform</li>
 <p>DirectX SDK's, OpenGL from SGI</p>

 <li>   Networking Core</li>
 <p>FreeBSD CVS Tree, Apple Talk</p> 

<li>Performance</li>

<li>Presentation and Composition</li>
<p>Chat, WPF, .Net Framework Reference Source</p>

<li>    Reliability, Security, and Privacy</li>
<li>    Runtime Experience</li>
<p>.NET Framework Reference Source, Dynamic Language Runtime, .NET MicroFramework, NanoFramework, Shared Source Common Language Infustructure</p>
<li>Search, View, and Command</li>
<p>Search Connectors, Webbase</p>
<li>Security & Identity</li>
<p>Phrack, MiniFuzz, OneFuzz, Windows Security Encyclopedia<p/>
 <li>Storage & Files Systems</li>
 <p>Pine, WinFS, Web Storage SDK,</p>
 <li>   Sustained Engineering</li>
 <li>   Telemetry</li>
 <li>   User-Centered Experience</li>
<p>UX Guidelines</p>
 <li>   Windows Online</li>
 <p>Silverlight, Silverlight SDK's, Silverlight Toolkit, Moonlight, OpenSilver, WinJS</p>
  <li>  Windows Update</li>
  <li>  Wireless and Networking services</li>
 <li>XAML</li>
 <p>Longhorn Build 4074 Samples, All in Code Framework</p>

<h2>Going Public</h2>
<p>Started at Moors and Cabot and have a $750 million perpetual licensing net worth and M&A may have a life event like a marriage or graduation for a liquidity event by turning liquidity event by turning value into liquidity with a withdrawal. Funded $99K by the actress Anne Hathaway paid my Hollywood lifetime dues and FDIC insured with $250K On SSDI no asset limit. On Medicare and Medicaid and have insurance. Own 8 archers of land and a house in the birthplace of country music. Mom gave me my Nasdaq application.</p>

<p>To begin a new project in college, work in the public->internal directory start in the SDKTOOLS We used Detiel in college. You might want the 6th Edtion. The later editions are kinda weak.</p>

<p>It's a good idea to compress a copy of the INTERNEL Directory before you start building projects. You might want to start with building Detours 1.5 and intalling Office 97 Professional to read and make powerpoints.</p>

<p>You might also want to start with nasm and masm; masm is more original</p>

<p>&copy; Jonathan Moore. All rights reserved. <a href="https://www.microsoft.com/en-us/legal">Microsoft Legal</a></p>

</section>
	</div> 
		
			
	
</html>