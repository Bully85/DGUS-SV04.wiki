<p>These steps will guide you through the process of flashing your touchscreen's firmware.</p>
<p>This process will require a micro SD card with a capacity under 8GB (larger micro SD cards might not work for this purpose).</p>
<h2 id="user-content-prerequisites"><a class="heading-link" href="[#prerequisites](view-source:https://github.com/Desuuuu/DGUS-reloaded-Klipper/wiki/Flashing-the-firmware#prerequisites)">Prerequisites<svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></h2>
<ol>
<li>Download the <code>DWIN_SET.tar.gz</code> archive from the <a href="[https://github.com/Desuuuu/DGUS-reloaded-Klipper/releases](view-source:https://github.com/Desuuuu/DGUS-reloaded-Klipper/releases)">latest release</a>.</li>
<li>Extract the content of the archive. You should now have a folder called <code>DWIN_SET</code>, which we'll use later.</li>
<li>
<em>Optional</em> - If you are coming from a different firmware, it is recommended to replace the <code>T5UID1.CFG</code> file in the <code>DWIN_SET</code> folder with the one available <a href="[https://github.com/Desuuuu/DGUS-reloaded-Klipper/blob/master/extras/flash_reset](view-source:https://github.com/Desuuuu/DGUS-reloaded-Klipper/blob/master/extras/flash_reset)">here</a>.</li>
</ol>
<h2 id="user-content-preparing-the-micro-sd"><a class="heading-link" href="[#preparing-the-micro-sd](view-source:https://github.com/Desuuuu/DGUS-reloaded-Klipper/wiki/Flashing-the-firmware#preparing-the-micro-sd)">Preparing the micro SD<svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></h2>
<ol>
<li>Start by formatting your micro SD card. Select <strong>FAT32</strong> for the file system and <strong>4096 bytes</strong> sector size (these parameters are strictly required for the procedure to work).</li>
<li>Copy the <code>DWIN_SET</code> folder from the archive you previously downloaded to the root of your micro SD card.</li>
<li>Unmount and unplug your micro SD card.</li>
</ol>
<p><g-emoji class="g-emoji" alias="warning">⚠️</g-emoji> <strong>You must use the <code>DWIN_SET</code> folder from the release archive, not the repository</strong> <g-emoji class="g-emoji" alias="warning">⚠️</g-emoji></p>
<h2 id="user-content-flashing-the-touchscreen"><a class="heading-link" href="[#flashing-the-touchscreen](view-source:https://github.com/Desuuuu/DGUS-reloaded-Klipper/wiki/Flashing-the-firmware#flashing-the-touchscreen)">Flashing the touchscreen<svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></h2>
<ol>
<li>Turn off and unplug your printer (both power and USB).</li>
<li>You will need to access the micro SD slot on the back of the touchscreen (not the one that could be on your mainboard). If necessary, open the printer to be able to access this slot.</li>
<li>Insert the micro SD card into the slot.</li>
<li>Plug the printer's power cable back (and only the power cable) and turn the printer on.</li>
<li>After a few second, the screen's background will turn blue and the flashing procedure will begin.</li>
<li><strong>Do not cut power to the printer while the flashing procedure is running!</strong></li>
<li>When the procedure ends, you will be back on the page with a blue background. There will be an <strong>END</strong> message at the top and you'll be presented with a summary of what was flashed.</li>
<li>At this point, you can turn your printer back off, remove the micro SD card from the touchscreen and reassemble your printer if you had to disassemble it previously.</li>
</ol>
<p>You're now done with flashing your touchscreen's firmware.</p>

       