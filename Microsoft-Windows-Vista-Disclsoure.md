<!DOCTYPE html>
<html lang="en-US">
	<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
		<meta charset="utf-8" />
		<title>Installing the RC1 version of Windows Vista and the August 2006 CTP release of Windows Server Code Name “Longhorn”</title>
		<style>
			body { font-family:'Times New Roman'; font-size:12pt }
			h1, h2, h3, h4, p { margin:0pt }
			li { margin-top:0pt; margin-bottom:0pt }
			h1 { margin:12pt 0pt 3pt; text-align:left; page-break-after:avoid; widows:2; orphans:2; font-family:Arial; font-size:16pt; font-weight:bold }
			h2 { margin:12pt 0pt 3pt; text-align:left; page-break-after:avoid; widows:2; orphans:2; font-family:'Segoe UI'; font-size:12pt; font-weight:bold; font-style:italic }
			h3 { margin:12pt 0pt 3pt; text-align:left; page-break-after:avoid; widows:2; orphans:2; font-family:Arial; font-size:13pt; font-weight:bold }
			h4 { margin:12pt 0pt 3pt; text-align:left; page-break-after:avoid; widows:2; orphans:2; font-size:14pt; font-weight:bold }
			.AlertText { margin:3pt 0pt 3pt 18pt; text-align:left; line-height:13pt; widows:2; orphans:2; font-family:Verdana; font-size:10pt }
			.BalloonText { margin-right:0pt; margin-left:0pt; text-align:left; widows:2; orphans:2; font-family:Tahoma; font-size:8pt }
			.BulletedList1 { margin-right:0pt; margin-left:36pt; text-indent:-18pt; text-align:left; widows:2; orphans:2; font-family:'Segoe UI'; font-size:12pt }
			.CommentSubject { margin-right:0pt; margin-left:0pt; text-align:left; widows:2; orphans:2; font-size:10pt; font-weight:bold }
			.CommentText { margin-right:0pt; margin-left:0pt; text-align:left; widows:2; orphans:2; font-size:10pt }
			.Footer { margin-right:0pt; margin-left:0pt; text-align:left; widows:2; orphans:2; font-size:12pt }
			.Header { margin-right:0pt; margin-left:0pt; text-align:left; widows:2; orphans:2; font-size:12pt }
			.ListParagraph { margin-right:0pt; margin-left:36pt; text-align:left; widows:2; orphans:2; font-size:12pt }
			.NumberedList1 { margin:3pt 0pt 3pt 18pt; text-indent:-18pt; text-align:left; line-height:13pt; widows:2; orphans:2; font-family:Verdana; font-size:10pt; color:#000000 }
			.NumberedList2 { margin:3pt 0pt 3pt 36pt; text-indent:-18pt; text-align:left; line-height:13pt; widows:2; orphans:2; font-family:Verdana; font-size:10pt; color:#000000 }
			.StyleSegoeUILeft05 { margin-right:0pt; margin-left:18pt; text-align:left; widows:2; orphans:2; font-family:'Segoe UI'; font-size:12pt }
			.TextinList1 { margin:3pt 0pt 3pt 18pt; text-align:left; line-height:13pt; widows:2; orphans:2; font-family:Verdana; font-size:10pt }
			span.BalloonTextChar { widows:0; orphans:0; font-family:Tahoma; font-size:8pt }
			span.BulletedList1Char { widows:0; orphans:0; font-family:'Segoe UI'; font-size:12pt }
			span.CommentReference { widows:0; orphans:0; font-size:8pt }
			span.CommentSubjectChar { widows:0; orphans:0; font-size:10pt; font-weight:bold }
			span.CommentTextChar { widows:0; orphans:0; font-size:10pt }
			span.DefaultParagraphFont { widows:0; orphans:0 }
			span.FollowedHyperlink { widows:0; orphans:0; text-decoration:underline; color:#800080 }
			span.FooterChar { widows:0; orphans:0; font-size:12pt }
			span.HeaderChar { widows:0; orphans:0; font-size:12pt }
			span.Heading1Char { widows:0; orphans:0; font-family:Arial; font-size:16pt; font-weight:bold }
			span.Heading2Char { widows:0; orphans:0; font-family:'Segoe UI'; font-size:12pt; font-weight:bold; font-style:italic }
			span.Heading3Char { widows:0; orphans:0; font-family:Cambria; font-size:13pt; font-weight:bold }
			span.Heading4Char { widows:0; orphans:0; font-family:Calibri; font-size:14pt; font-weight:bold }
			span.Hyperlink { widows:0; orphans:0; text-decoration:underline; color:#0000ff }
			span.LabelEmbedded { widows:0; orphans:0; font-family:Verdana; font-size:10pt; font-weight:bold }
			span.PageNumber { widows:0; orphans:0 }
			span.Placeholder { widows:0; orphans:0; font-style:italic }
			span.System { widows:0; orphans:0; font-weight:bold }
			span.UI { widows:0; orphans:0; font-weight:bold; color:#808080 }
@media (max-width: 900px) { 
img { 
   max-width: 100%;
   height: auto;
}

.table-container {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
}

table {
    width: 100%;
    border-collapse: collapse;
}

td, th {
    padding: 8px;
    text-align: left;
    border: 1px solid #ddd;
}
}	


		</style>
	</head>
	<body>
		<div>
			<h1 style="font-size:14pt">
				<span style="font-family:'Segoe UI'">Installing Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista</span>
			</h1>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This document provides general information that you should know before installing Microsoft® Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista™.</span>
			</p>
			<h2>
				Installation instructions
			</h2>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">These are instructions for:</span>
			</p>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Upgrading Windows when you already have a version of Windows on your computer and you want to keep your files, settings, and programs.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Installing a new version of Windows when: </span>
					<ul style="margin-right:0pt; margin-left:0pt; padding-left:0pt">
						<li style="margin-left:29pt; padding-left:7pt">
							<span style="font-family:'Segoe UI'">You want to replace your current operating system.</span>
						</li>
						<li style="margin-left:29pt; padding-left:7pt">
							<span style="font-family:'Segoe UI'">You have an operating system installed on your computer and you want to install Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">on an available, separate partition of your hard disk.</span>
						</li>
						<li style="margin-left:29pt; padding-left:7pt">
							<span style="font-family:'Segoe UI'">You have a computer with no operating system installed.</span>
						</li>
					</ul>
				</li>
			</ul>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">Before you upgrade or install Windows:</span>
			</h4>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Check the Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">package to make sure your computer meets the system requirements.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Have your Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista installation disc</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">(CD or DVD) ready.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Decide whether to install a 32-bit or 64-bit edition of Windows Vista. For more information, go to windowsvista.com/64-bit.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Find your 25-character Windows product key</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">on your computer or on the installation disc holder</span><strong><span style="font-family:'Segoe UI'; "> </span></strong><span style="font-family:'Segoe UI'">inside the Windows package. </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Update your antivirus program (if needed), run it, and then disable it.</span><strong><span style="font-family:'Segoe UI'; "> </span></strong><span style="font-family:'Segoe UI'">After you install Windows, remember to enable the antivirus program, or install new antivirus software that works with Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Write down the name of your computer if you will be connected to a network.</span><strong><span style="font-family:'Segoe UI'; ">&#xa0;</span></strong><span style="font-family:'Segoe UI'">If you’re running Windows XP, here’s how to find your computer’s name: Click </span><strong><span style="font-family:'Segoe UI'; ">Start</span></strong><span style="font-family:'Segoe UI'">, right-click </span><strong><span style="font-family:'Segoe UI'; ">Computer</span></strong><span style="font-family:'Segoe UI'">, and then click </span><strong><span style="font-family:'Segoe UI'; ">Properties</span></strong><span style="font-family:'Segoe UI'">. Your computer's name is displayed on the </span><strong><span style="font-family:'Segoe UI'; ">Computer Name</span></strong><span style="font-family:'Segoe UI'"> tab. </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Connect to the Internet. Make sure your Internet connection is working so you can get the latest installation updates. If you don’t have an Internet connection, you can still upgrade or install Windows.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Read “What you should know before installing Windows Vista” located near the end of this document.</span>
				</li>
			</ul>
			<p style="margin-left:18pt; font-size:10pt">
				<strong><span style="font-family:'Segoe UI'; ">Important</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Before installing Windows, be sure to disable all antivirus software and back up your files to an external hard disk, DVD or CD, USB flash drive, or network folder.</span>
			</p>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">To upgrade to Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista</span>
			</h4>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Choose to upgrade if you want to keep your files, settings, and programs and your current version of Windows can be upgraded. If your version of Windows cannot be upgraded, you'll need to install a new, or “clean,” copy of Windows (see below).</span>
			</p>
			<p style="margin-left:18pt; font-size:10pt">
				<strong><span style="font-family:'Segoe UI'; ">Notes</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista does not support Serial Key devices. If you are upgrading and you currently use Serial Keys with an alternative input device, you must turn off Serial Keys and install another input option before the upgrade. To turn off Serial Keys in Windows XP, open </span><strong><span style="font-family:'Segoe UI'; ">Accessibility Options </span></strong><span style="font-family:'Segoe UI'">in </span><strong><span style="font-family:'Segoe UI'; ">Control Panel</span></strong><span style="font-family:'Segoe UI'">. On the </span><strong><span style="font-family:'Segoe UI'; ">General</span></strong><span style="font-family:'Segoe UI'"> tab, under </span><strong><span style="font-family:'Segoe UI'; ">Serial Key devices</span></strong><span style="font-family:'Segoe UI'">, clear the </span><strong><span style="font-family:'Segoe UI'; ">Use Serial Keys</span></strong><span style="font-family:'Segoe UI'"> check box. For more information, go to the Microsoft Accessibility website (www.microsoft.com/enable).</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">You cannot start, or “boot,” your computer from the Windows Vista upgrade disc. </span>
				</li>
			</ul>
			<p style="margin-left:18pt; font-size:6pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<ol style="margin:0pt; padding-left:0pt">
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Insert the Windows installation disc into your computer's DVD or CD drive.
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					To see if your computer can run Windows Vista, open Windows Vista Upgrade Advisor by clicking “Check compatibility online.” (This step is optional.) 
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Install Windows</strong> page, click <strong>Install now</strong>.
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Get important updates for installation</strong> page, we recommend getting the latest updates to help ensure a successful installation and to help protect your computer against security threats. You will need an Internet connection to get these updates.
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Type your product key for activation</strong> page, we strongly suggest that you type your 25-character product key to help avoid problems during activation.
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Please read the license terms</strong> page, if you accept the license terms, click <strong>I accept the license terms</strong>.
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Which type of installation do you want?</strong> page, click <strong>Upgrade</strong>. 
				</li>
				<li style="margin-left:30.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Continue to follow the instructions.
				</li>
			</ol>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">To install a new, or “clean,” copy of Windows Vista </span>
			</h4>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">When you install a new, or “clean,” copy of Windows, your existing version of Windows, including all of your files, settings, and programs, is automatically replaced. You can back up your files and settings, but you must manually reinstall your programs when the installation is done.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Install a new or “clean,” copy of Windows if:</span>
			</p>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Your current operating system cannot be upgraded to Windows Vista.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Your computer has no operating system installed.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">You don’t want to keep your existing files, settings, and programs.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">You want to partition your hard disk and install Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista on a specific partition.</span>
				</li>
			</ul>
			<p style="margin-left:18pt; font-size:6pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<ol style="margin:0pt; padding-left:0pt">
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Turn on your computer, insert the Windows installation disc into your computer's DVD or CD drive, and then do one of the following:
				</li>
			</ol>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If your computer already has an operating system installed and you don't want to create, extend, delete, or format partitions, go to step</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">2.</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If your computer has no operating system installed, or if you want to create, extend, delete, or format partitions, you need to restart your computer while the installation disc is inserted in the DVD or CD drive. Your computer will then start from the installation disc. If you are asked to press a key to start from DVD or CD, press any key. If the </span><strong><span style="font-family:'Segoe UI'; ">Install Windows</span></strong><span style="font-family:'Segoe UI'"> page is displayed, go to step</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">2. </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If the Install Windows page is not displayed and you're not asked to press a key to start from DVD or CD, you might have to specify that your computer use its DVD or CD drive as the startup device. This means that you need to set the DVD or CD drive to be the first startup device in the basic input/output system (BIOS). Here's how to do that:</span>
					<ol style="margin-right:0pt; margin-left:0pt; padding-left:0pt; list-style-type:lower-latin">
						<li style="margin-left:12.26pt; padding-left:5.74pt; font-family:'Segoe UI'">
							Turn on your computer, insert the Windows installation disc, and then restart your computer.
						</li>
						<li style="margin-left:13.05pt; padding-left:4.95pt; font-family:'Segoe UI'">
							Newer computers usually display a startup or "boot” menu. On the startup menu, select "BIOS setup," or "BIOS settings," or something similar, and then press the appropriate key when prompted to display the BIOS setup screen.
						</li>
					</ol>
				</li>
			</ul>
			<p class="AlertText" style="margin-left:54pt">
				<strong><span style="font-family:'Segoe UI'; ">Warning</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Updating the BIOS is an advanced procedure, and if an error occurs, your computer could stop working. Be sure to follow the manufacturer’s instructions exactly. </span>
			</p>
			<p class="AlertText" style="margin-left:54pt">
				<strong><span style="font-family:'Segoe UI'; ">Note</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Procedures for updating the BIOS vary depending on the manufacturer. Check the information that came with your computer or go to the manufacturer’s website. </span>
			</p>
			<ol start="3" style="margin:0pt; padding-left:0pt; list-style-type:lower-latin">
				<li style="margin-left:47.79pt; padding-left:6.21pt; font-family:'Segoe UI'; font-size:10pt">
					On the BIOS setup screen, select the option called “Boot order,” or something similar.
				</li>
				<li style="margin-left:49.06pt; padding-left:4.94pt; font-family:'Segoe UI'; font-size:10pt">
					Select your DVD or CD drive as the first startup device. 
				</li>
				<li style="margin-left:48.4pt; padding-left:5.6pt; font-family:'Segoe UI'; font-size:10pt">
					Restart your computer, and then start Windows from the installation DVD or CD as previously described.&#xa0; 
				</li>
			</ol>
			<ol start="2" style="margin:0pt; padding-left:0pt">
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					To see if your computer can run Windows Vista, open Windows Vista Upgrade Advisor by clicking “Check compatibility online.” (This step is optional.)
				</li>
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Install Windows</strong> page, follow any instructions that appear, and then click <strong>Install now</strong>.
				</li>
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Get important updates for installation</strong> page, we recommend getting the latest updates to help ensure a successful installation and to help protect your computer against security threats. You will need an Internet connection to get these updates. 
				</li>
			</ol>
			<p class="AlertText" style="margin-left:54pt">
				<strong><span style="font-family:'Segoe UI'; ">Note</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">This page will not appear if you start Windows from the installation disc. </span>
			</p>
			<ol start="5" style="margin:0pt; padding-left:0pt">
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Type your product key for activation</strong> page, we strongly suggest that you type your 25-character product key to help avoid problems during activation.
				</li>
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Please read the license terms</strong> page, if you accept the license terms, click <strong>I accept the license terms</strong>.
				</li>
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Which type of installation do you want?</strong> page, click <strong>Custom</strong>.
				</li>
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					On the <strong>Where do you want to install Windows?</strong> page, do one of the following:
				</li>
			</ol>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If you don't want to install Windows on a specific partition or create partitions on your hard disk, click </span><strong><span style="font-family:'Segoe UI'; ">Next </span></strong><span style="font-family:'Segoe UI'">to begin the installation. </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If you want to install Windows on a specific partition and have an existing partition with enough free space, select the partition you want to use, and then click </span><strong><span style="font-family:'Segoe UI'; ">Next</span></strong><span style="font-family:'Segoe UI'"> to begin the installation. (If you do this, be sure to install Windows on a different partition from the one where your current version of Windows is installed.) </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If you want to create, extend, delete, or format a partition, and you started Windows from the installation disc, click </span><strong><span style="font-family:'Segoe UI'; ">Drive</span></strong><span style="font-family:'Segoe UI'"> </span><strong><span style="font-family:'Segoe UI'; ">options (advanced)</span></strong><span style="font-family:'Segoe UI'">, click the option you want, and then follow the instructions. </span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">If you want to create, extend, delete, or format a partition, and you did not start Windows from the installation disc, follow the instructions in the second option of step 1 above, and then follow the instructions. </span>
				</li>
			</ul>
			<ol start="9" style="margin:0pt; padding-left:0pt">
				<li style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Continue to follow the instructions.
				</li>
			</ol>
			<p class="AlertText">
				<strong><span style="font-family:'Segoe UI'; ">Important</span></strong><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Be sure to enable existing, or install new, antivirus software after the installation is complete.</span>
			</p>
			<h2>
				What you should know before installing Windows Vista
			</h2>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This section lists the issues that you should know about before you install Windows Vista. For information about all other known issues, read the release notes online (http://go.microsoft.com/fwlink/?LinkID=66576). </span>
			</p>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">Windows Task Scheduler tasks do not function when upgrading</span>
			</h4>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This issue applies to you if you are upgrading to Windows Vista from a computer running Windows XP or the RC1 version of Windows Vista and you use Windows Task Scheduler.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">If you have changed your computer name, user name, domain, or password, any tasks that you have specified in Windows Task Scheduler will not function properly after you upgrade to Windows Vista. To avoid this problem, before you upgrade, use Task Scheduler to update the tasks with the information, or credentials, you changed. To update a task with this information, use one of the following procedures:</span>
			</p>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="ListParagraph" style="margin-left:27.6pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Windows XP: Click </span><strong><span style="font-family:'Segoe UI'; ">Start</span></strong><span style="font-family:'Segoe UI'">, click </span><strong><span style="font-family:'Segoe UI'; ">Control Panel</span></strong><span style="font-family:'Segoe UI'">, click </span><strong><span style="font-family:'Segoe UI'; ">Performance and Maintenance</span></strong><span style="font-family:'Segoe UI'">, and then click </span><strong><span style="font-family:'Segoe UI'; ">Scheduled Tasks</span></strong><span style="font-family:'Segoe UI'">. Right-click the task you want to change, and then click </span><strong><span style="font-family:'Segoe UI'; ">Properties</span></strong><span style="font-family:'Segoe UI'">. In the task’s properties window, click the </span><strong><span style="font-family:'Segoe UI'; ">Security</span></strong><span style="font-family:'Segoe UI'"> tab, and then set the permissions and credentials used to run the task. </span>
				</li>
				<li class="ListParagraph" style="margin-left:27.6pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">RC1 version of Windows Vista: Click the </span><strong><span style="font-family:'Segoe UI'; ">Start</span></strong><span style="font-family:'Segoe UI'"> button, click </span><strong><span style="font-family:'Segoe UI'; ">Control Panel</span></strong><span style="font-family:'Segoe UI'">, click </span><strong><span style="font-family:'Segoe UI'; ">System and Maintenance</span></strong><span style="font-family:'Segoe UI'">, click </span><strong><span style="font-family:'Segoe UI'; ">Administrative Tools</span></strong><span style="font-family:'Segoe UI'">, and then double-click </span><strong><span style="font-family:'Segoe UI'; ">Task Scheduler</span></strong><span style="font-family:'Segoe UI'">. Select a task, click </span><strong><span style="font-family:'Segoe UI'; ">Properties</span></strong><span style="font-family:'Segoe UI'">, and then, on the </span><strong><span style="font-family:'Segoe UI'; ">General</span></strong><span style="font-family:'Segoe UI'"> tab, set the security options with the correct credentials to run the task. </span>
				</li>
			</ul>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">After you update tasks, make sure they work correctly before you upgrade to Windows Vista. To do this, right-click the task, and then click </span><strong><span style="font-family:'Segoe UI'; ">Run</span></strong><span style="font-family:'Segoe UI'">. </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">In addition, when upgrading from the RC1 version of Windows Vista, any modifications that you have made to the default tasks (tasks that come pre-installed with Windows) will be overwritten by the new default configuration.</span>
			</p>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">Upgrading is not supported for some language versions of Windows XP</span>
			</h4>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Upgrading from the following language versions of Windows XP to the matching language of Windows Vista is not supported:</span>
			</p>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="ListParagraph" style="margin-left:27.6pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Windows XP with the following Language Interface Packs installed: Bulgarian, Croatian, Estonian, Latvian, Lithuanian, Romanian, Serbian-Latin, Slovak, Slovenian, Thai, or Ukrainian.</span>
				</li>
				<li class="ListParagraph" style="margin-left:27.6pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Windows XP Media Center Edition: Traditional Chinese (Hong Kong), Traditional Chinese (Taiwan), Czech, Danish, Finnish, Norwegian (Bokmål), Polish, Portuguese (Portugal), Russian, Spanish, Swedish, or Turkish.</span>
				</li>
				<li class="ListParagraph" style="margin-left:27.6pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Windows XP Tablet PC Edition: Czech, Danish, Dutch, Finnish, Hungarian, Italian, Norwegian, Polish, Portuguese (Brazil), Portuguese (Portugal), Russian, Spanish, Swedish, and Turkish. </span>
				</li>
			</ul>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">If you have one of these operating systems, you will need to perform a clean installation of Windows Vista. Before you do this, be sure to disable all antivirus software and back up your files to an external hard disk, DVD or CD, USB flash drive, or network folder. </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">To perform a clean installation, you have three options:</span>
			</p>
			<ol style="margin:0pt; padding-left:0pt">
				<li class="ListParagraph" style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Reformat the partition on which Windows XP is located and then install Windows Vista on that partition. Do this if you have backed up your files. 
				</li>
				<li class="ListParagraph" style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Install Windows Vista onto another partition and keep your Windows XP installation on the same computer. You can do this if you have enough disk space for both operating systems.
				</li>
				<li class="ListParagraph" style="margin-left:12.56pt; padding-left:5.44pt; font-family:'Segoe UI'; font-size:10pt">
					Install Windows Vista onto the same partition as Windows XP without reformatting it. Do this if you want the previous Windows XP installation to be saved to the WINDOWS.OLD directory on your computer. You can access or remove this directory after the installation completes. Files that were previously located in the My Documents folder will not be automatically transferred to the Documents folder in Windows Vista.&#xa0; 
				</li>
			</ol>
			<h4 style="font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright for DVD Maker, Movie Maker, and Windows Photo Gallery</span>
			</h4>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">The following statement applies to these applications:</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">“Manufactured under license from Dolby Laboratories. “Dolby” and the double-D symbol are trademarks of Dolby Laboratories. Confidential unpublished works. Copyright 1992-1997 Dolby Laboratories. All rights reserved.”</span>
			</p>
			<h2>
				Image credits
			</h2>
			<ul style="margin:0pt; padding-left:0pt">
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Gerber daisy image: © Microsoft Corporation</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Goldfish image: © GK Hart/Vikki Hart/The Image Bank/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Sports image: © Ian Mckinnell/Photographer's Choice/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Robot image: © CSA Plastock/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Puppy image: © GK &amp; Vikki Hart/Iconica/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Chess image: © Gregor Schuster/Iconica/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Kitten image: © Peter Cade/Stone/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Energy image: © Michael Banks/Stone+/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Starfish image: © Wolcott Henry/National Geographic/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Green leaf image: © Joel Sartore/National Geographic/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Bonsai image: © DAJ/Getty Images</span>
				</li>
				<li class="BulletedList1" style="margin-left:27.6pt; text-indent:0pt; padding-left:8.4pt; font-family:serif; font-size:10pt">
					<span style="font-family:'Segoe UI'">Bass Clef image: © Darren Hopes/Digital Vision/Getty Images</span>
				</li>
			</ul>
			<h2>
				Copyright
			</h2>
			<p style="font-size:10pt">
				<span style="font-family:'Segoe UI'">This document is provided for informational purposes only and Microsoft makes no warranties, either express or implied, in this document. Information in this document, including URL and other Internet website references, is subject to change without notice. The entire risk of the use or the results from the use of this document remains with the user. Unless otherwise noted, the companies, organizations, products, domain names, e-mail addresses, logos, people, places, and events depicted in examples herein are fictitious. No association with any real company, organization, product, domain name, e-mail address, logo, person, place, or event is intended or should be inferred. Complying with all applicable copyright laws is the responsibility of the user. Without limiting the rights under copyright, no part of this document may be reproduced, stored in or introduced into a retrieval system, or transmitted in any form or by any means (electronic, mechanical, photocopying, recording, or otherwise), or for any purpose, without the express written permission of Microsoft Corporation.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Microsoft may have patents, patent applications, trademarks, copyrights, or other intellectual property rights covering subject matter in this document. Except as expressly provided in any written license terms from Microsoft, the furnishing of this document does not give you any license to these patents, trademarks, copyrights, or other intellectual property. </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">© 2006 Microsoft Corporation.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">All rights reserved.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Microsoft, MS-DOS, Visual Basic, Visual Studio, Windows, Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">NT, Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Server, Windows</span><span style="font-family:'Segoe UI'">&#xa0;</span><span style="font-family:'Segoe UI'">Vista, Active Directory, Windows Aero, Windows BitLocker, Windows HotStart, Windows ReadyBoost, Windows ReadyDrive, Windows SideShow, and Windows SuperFetch are either registered trademarks or trademarks of Microsoft Corporation in the United States or other countries or regions.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This product contains graphics filter software; this software is based in part on the work of the Independent JPEG Group. </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This product includes software developed by the University of California, Berkeley and its contributors.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This product includes software from the 'zlib' general purpose compression library.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Regents of The University of Michigan. Because Microsoft has included the Regents of The University of Michigan software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1995, 1996 Regents of The University of Michigan.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">All Rights Reserved.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appears in all copies and that both that copyright notice and this permission notice appear in supporting documentation, and that the name of The University of Michigan not be used in advertising or publicity pertaining to distribution of the software without specific, written prior permission. This software is supplied as is without expressed or implied warranties of any kind.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Massachusetts Institute of Technology. Because Microsoft has included the Massachusetts Institute of Technology software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1989, 1994 by the Massachusetts Institute of Technology.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">All Rights Reserved.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Export of this software from the United States of America may require a specific license from the United States Government. It is the responsibility of any person or organization contemplating export to obtain such a license before exporting.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">WITHIN THAT CONSTRAINT, permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation, and that the name of M.I.T. not be used in advertising or publicity pertaining to distribution of the software without specific, written prior permission.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">M.I.T. makes no representations about the suitability of this software for any purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">It is provided "as is" without express or implied warranty.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1989, 1990 by the Massachusetts Institute of Technology.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">All Rights Reserved.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Export of this software from the United States of America may require a specific license from the United States Government. It is the responsibility of any person or organization contemplating export to obtain such a license before exporting.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">WITHIN THAT CONSTRAINT, permission to use, copy, modify, and distribute this software and its documentation for any purpose and without fee is hereby granted, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation, and that the name of M.I.T. not be used in advertising or publicity pertaining to distribution of the software without specific, written prior permission.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">M.I.T. makes no representations about the suitability of this software for any purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">It is provided "as is" without express or implied warranty.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Under U.S. law, this software may not be exported outside the US without license from the U.S. Commerce department.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of University of Southern California. Because Microsoft has included the University of Southern California software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1996 by the University of Southern California</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">All rights reserved.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, and distribute this software and its documentation in source and binary forms for any purpose and without fee is hereby granted, provided that both the above copyright notice and this permission notice appear in all copies, and that any documentation, advertising materials, and other materials related to such distribution and use acknowledge that the software was developed in part by the University of Southern California, Information Sciences Institute.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">The name of the University may not be used to endorse or promote products derived from this software without specific prior written permission.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">THE UNIVERSITY OF SOUTHERN CALIFORNIA makes no representations about the suitability of this software for any purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">THIS SOFTWARE IS PROVIDED "AS IS" AND WITHOUT ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, WITHOUT LIMITATION, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Other copyrights might apply to parts of this software and are so noted when applicable.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of RSA Data Security, Inc. Because Microsoft has included the RSA Data Security, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1990, RSA Data Security, Inc. All rights reserved.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">License to copy and use this software is granted provided that it is identified as the "RSA Data Security, Inc. MD5 Message-Digest Algorithm" in all material mentioning or referencing this software or this function. License is also granted to make and use derivative works provided that such works are identified as "derived from the RSA Data Security, Inc. MD5 Message-Digest Algorithm" in all material mentioning or referencing the derived work.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">RSA Data Security, Inc. makes no representations concerning either the merchantability of this software or the suitability of this software for any particular purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">It is provided "as is" without express or implied warranty of any kind.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">These notices must be retained in any copies of any part of this documentation and/or software.</span><span style="font-family:'Segoe UI'">&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0; </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Luigi Rizzo. Because Microsoft has included the Luigi Rizzo software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">© 1997-98 Luigi Rizzo (luigi@iet.unipi.it)</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions derived from code by Phil Karn (karn@ka9q.ampr.org), Robert Morelos-Zaragoza (robert@spectra.eng.hawaii.edu) and Hari Thirumoorthy (harit@spectra.eng.hawaii.edu), Aug 1995</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">THIS SOFTWARE IS PROVIDED BY THE AUTHORS “AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of W3C. Because Microsoft has included the W3C software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">W3C ® SOFTWARE NOTICE AND LICENSE</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">http://www.w3.org/Consortium/Legal/2002/copyright-software-20021231</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This work (and included software, documentation such as READMEs, or other related items) is being provided by the copyright holders under the following license. By obtaining, using and/or copying this work, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to copy, modify, and distribute this software and its documentation, with or</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">without modification, for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the software and documentation or portions thereof, including modifications:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">1. The full text of this NOTICE in a location viewable to users of the redistributed or derivative work. </span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">2. Any pre-existing intellectual property disclaimers, notices, or terms and conditions.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">If none exist, the W3C Software Short Notice should be included (hypertext is preferred, text is permitted) within the body of any redistributed or derivative code. </span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">3. Notice of any changes or modifications to the files, including the date changes were made. (We recommend you provide URLs to the location from which the code is derived.) </span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">THIS SOFTWARE AND DOCUMENTATION IS PROVIDED "AS IS," AND COPYRIGHT HOLDERS MAKE NO</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">REPRESENTATIONS OR WARRANTIES, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO, WARRANTIES OF MERCHANTABILITY OR FITNESS FOR ANY PARTICULAR PURPOSE OR THAT THE USE OF THE SOFTWARE OR DOCUMENTATION WILL NOT INFRINGE ANY THIRD PARTY PATENTS, COPYRIGHTS, TRADEMARKS OR OTHER RIGHTS.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">COPYRIGHT HOLDERS WILL NOT BE LIABLE FOR ANY DIRECT, INDIRECT, SPECIAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF ANY USE OF THE SOFTWARE OR DOCUMENTATION.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">The name and trademarks of copyright holders may NOT be used in advertising or publicity pertaining to the software without specific, written prior permission. Title to copyright in this software and any associated documentation will at all times remain with copyright holders.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Sun Microsystems, Inc. Because Microsoft has included the Sun Microsystems, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Sun RPC is a product of Sun Microsystems, Inc. and is provided for unrestricted use provided that this legend is included on all tape media and as a part of the software program in whole or part.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">Users may copy or modify Sun RPC without charge, but are not authorized to license or distribute it to anyone else except as part of a product or program developed by the user.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">SUN RPC IS PROVIDED AS IS WITH NO WARRANTIES OF ANY KIND INCLUDING THE WARRANTIES OF DESIGN, MERCHANTIBILITY AND FITNESS FOR A PARTICULAR PURPOSE, OR ARISING FROM A COURSE OF DEALING, USAGE OR TRADE PRACTICE.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Sun RPC is provided with no support and without any obligation on the part of Sun Microsystems, Inc. to assist in its use, correction, modification or enhancement.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">SUN MICROSYSTEMS, INC. SHALL HAVE NO LIABILITY WITH RESPECT TO THE INFRINGEMENT OF COPYRIGHTS, TRADE SECRETS OR ANY PATENTS BY SUN RPC OR ANY PART THEREOF.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">In no event will Sun Microsystems, Inc. be liable for any lost revenue or profits or other special, indirect and consequential damages, even if Sun has been advised of the possibility of such damages.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Sun Microsystems, Inc.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">2550 Garcia Avenue</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Mountain View, California</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">94043</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of OpenVision Technologies, Inc.. Because Microsoft has included the OpenVision Technologies, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1993 by OpenVision Technologies, Inc.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, distribute, and sell this software and its documentation for any purpose is hereby granted without fee, provided that the above copyright notice appears in all copies and that both that copyright notice and this permission notice appear in supporting documentation, and that the name of OpenVision not be used in advertising or publicity pertaining to distribution of the software without specific, written prior permission. OpenVision makes no representations about the suitability of this software for any purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">It is provided "as is" without express or implied warranty.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">OPENVISION DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE, INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS, IN NO EVENT SHALL OPENVISION BE LIABLE FOR ANY SPECIAL, INDIRECT OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Andrei Alexandrescu. Because Microsoft has included the Andrei Alexandrescu software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">The Loki Library</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright </span><span style="font-family:'Century Gothic'">©</span><span style="font-family:'Segoe UI'"> 2001 by Andrei Alexandrescu</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">This code accompanies the book:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Alexandrescu, Andrei. "Modern C++ Design: Generic Programming and Design Patterns Applied". Copyright © 2001. Addison-Wesley.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, distribute and sell this software for any purpose is hereby granted without fee, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">The author or Addison-Welsey Longman make no representations about the suitability of this software for any purpose. It is provided "as is" without express or implied warranty.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Unicode, Inc. Because Microsoft has included the Unicode, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">COPYRIGHT AND PERMISSION NOTICE</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1991-2005 Unicode, Inc. All rights reserved. Distributed under the Terms of Use in http://www.unicode.org/copyright.html.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission is hereby granted, free of charge, to any person obtaining a copy of the Unicode data files and any associated documentation (the "Data Files") or Unicode software and any associated documentation (the "Software") to deal in the Data Files or Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, and/or sell copies of the Data Files or Software, and to permit persons to whom the Data Files or Software are furnished to do so, provided that (a) the above copyright notice(s) and this permission notice appear with all copies of the Data Files or Software, (b) both the above copyright notice(s) and this permission notice appear in associated documentation, and (c) there is clear notice in each modified Data File or in the Software as well as in the documentation associated with the Data File(s) or Software that the data or software has been modified.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF THIRD PARTY RIGHTS. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA FILES OR SOFTWARE.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Except as contained in this notice, the name of a copyright holder shall not be used in advertising or otherwise to promote the sale, use or other dealings in these Data Files or Software without prior written authorization of the copyright holder.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this work are derived from "The Draft Standard C++ Library" Copyright © 1995 by P.J. Plauger, both of which are published by Prentice-Hall and used with permission.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Sam Leffler &amp; Silicon Graphics, Inc.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">Because Microsoft has included the Sam Leffler &amp; Silicon Graphics, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1988-1996 Sam Leffler</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1991-1996 Silicon Graphics, Inc.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, distribute, and sell this software and its documentation for any purpose is hereby granted without fee, provided that (i) the above copyright notices and this permission notice appear in all copies of the software and related documentation, and (ii) the names of Sam Leffler and Silicon Graphics may not be used in any advertising or publicity relating to the software without the specific, prior written permission of Sam Leffler and Silicon Graphics.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">THE SOFTWARE IS PROVIDED "AS-IS" AND WITHOUT WARRANTY OF ANY KIND,EXPRESS, IMPLIED OR OTHERWISE, INCLUDING WITHOUT LIMITATION, ANY WARRANTY OF MERCHANTABILITY OR FITNESS FOR A PARTICULAR PURPOSE.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">IN NO EVENT SHALL SAM LEFFLER OR SILICON GRAPHICS BE LIABLE FOR ANY SPECIAL, INCIDENTAL, INDIRECT OR CONSEQUENTIAL DAMAGES OF ANY KIND, OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER OR NOT ADVISED OF THE POSSIBILITY OF DAMAGE, AND ON ANY THEORY OF LIABILITY, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Hewlett-Packard Company. Because Microsoft has included the Hewlett-Packard Company software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1994 Hewlett-Packard Company</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Permission to use, copy, modify, distribute and sell this software and its documentation for any purpose is hereby granted without fee, provided that the above copyright notice appear in all copies and that both that copyright notice and this permission notice appear in supporting documentation.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">Hewlett-Packard Company and Microsoft Corporation make no representations about the suitability of this software for any purpose.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">It is provided "as is" without express or implied warranty.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Intel Corporation. Because Microsoft has included the Intel Corporation software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright © 1995 Intel Corporation</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Intel hereby grants you permission to copy, modify, and distribute this software and its documentation.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">Intel grants this permission provided that the above copyright notice appears in all copies and that both the copyright notice and this permission notice appear in supporting documentation.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">In addition, Intel grants this permission provided that you prominently mark as “not part of the original" any modifications made to this software or documentation, and that the name of Intel Corporation not be used in advertising or publicity pertaining to distribution of the software or the documentation without specific, written prior permission.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Intel Corporation provides this AS IS, WITHOUT ANY WARRANTY, EXPRESS OR IMPLIED, INCLUDING, WITHOUT LIMITATION, ANY WARRANTY OF MERCHANTABILITY FOR FITNESS FOR A PARTICULAR PURPOSE.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">Intel makes no guarantee or representations regarding the use of, or the results of the use of, the software and documentation in terms of correctness, accuracy, reliability, currentness, or otherwise; and you rely on the software, documentation and results solely at your own risk.</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">IN NO EVENT SHALL INTEL BE LIABLE FOR ANY LOSS OF USE, LOSS OF BUSINESS, LOSS OF PROFITS, INDIRECT, INCIDENTAL, SPECIAL OR CONSEQUENTIAL DAMAGES OF ANY KIND.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">IN NO EVENT SHALL INTEL'S TOTAL LIABILITY EXCEED THE SUM PAID TO INTEL FOR THE PRODUCT LICENSED HEREUNDER.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions Copyright © 1995 by Jeffrey Richter.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Spider Systems ® Limited. Because Microsoft has included the Spider Systems Limited software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1987 Spider Systems Limited</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1988 Spider Systems Limited</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1990 Spider Systems Limited</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of SGS-Thomson Microelectronics, Inc. Because Microsoft has included the SGS-Thomson Microelectronics, Inc. software in this product, Microsoft is required to include the following text that accompanied such software:</span>
			</p>
			<p style="margin-left:36pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Copyright 1996 SGS-Thomson Microelectronics, Inc.</span><span style="font-family:'Segoe UI'">&#xa0; </span><span style="font-family:'Segoe UI'">All Rights Reserved</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">The Combined PostScript Driver was the result of a cooperative development process by Adobe Systems Incorporated and Microsoft Corporation.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Portions of this software are based in part on the work of Seagate Software.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">Manufactured under license from Dolby Laboratories. “Dolby” and the double-D symbol are trademarks of Dolby Laboratories. Confidential unpublished works. Copyright 1992-1997 Dolby Laboratories. All rights reserved.</span><span style="font-family:'Segoe UI'; color:#000080"> </span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">All other trademarks are the property of their respective owners.</span>
			</p>
			<p style="margin-top:5pt; margin-bottom:5pt; font-size:10pt">
				<span style="font-family:'Segoe UI'">&#xa0;</span>
			</p>
			<div style="clear:both">
				<p class="Footer" style="text-align:right">
					<span class="PageNumber">1</span>
				</p>
			</div>
		</div>
	<p style="bottom: 10px; right: 10px; position: absolute;"><a href="https://wordtohtml.net/?utm_source=wth_free_doc_conversion_link&utm_medium=external" target="_blank" style="font-size:11px; color: #d0d0d0">Converted to HTML with WordToHTML.net</a><span style="font-size:11px; color: #d0d0d0"> | </span><a href="https://documentconverter.pro/?utm_source=wth_free_doc_conversion_link&utm_medium=external" target="_blank" style="font-size:11px; color: #d0d0d0">Document Converter for Windows</a></p>
<script type="module" src="https://static.cloudflareinsights.com/beacon.min.js/vce701823e78c4301a35b7e07294d87301792088814092" integrity="sha512-UKNk8GbxkABxKcXYuLkO16EleLGUkcvJWtpSNmExE0Too3ZaFAxTscNWEc1OdAv5/BikHawapSCaiD2XCmp+Bw==" data-cf-beacon='{"version":"2024.11.0","token":"4581d6a58cf94e929fad52deda295622","r":1,"spa":2}' crossorigin="anonymous"></script>
</body>
</html>