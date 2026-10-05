[Welcome to the nvda-add-on-packer wiki!](https://github.com/aibolem/nvda-add-on-packer/wiki/Home/)

# [NVDA Plugins link on RHVoice footer](https://github.com/aibolem/rhvoice/wiki):  https://github.com/aibolem/rhvoice/wiki

## Other voices: https://mytts.forum2x2.ru/f10-Русские-голоса

# NVDA Plugins Utility Manual

This plugin aims to be a utility package for both installed and uninstalled plugins.

In its various areas, it strives for speed by allowing you to perform actions on your plugins in bulk, rather than having to manage them one by one as in the plugin manager.

In subsequent versions, existing features will be improved, and new functions will be added.

This plugin can be launched from the Tools / NVDA Plugins Utilities menu.

The plugin does not have an assigned keyboard shortcut for quick access.

You can add a gesture in the Preferences / Input Gestures menu... and look for the NVDA Plugins Utilities category.

## Disclaimer

The end user is ultimately responsible for the use of this plugin.

While every effort has been made to ensure reliability, problems may arise. Therefore, the plugin author is not responsible for any issues that may occur as a result of using this plugin.

# Overview

The plugin is divided into 3 sections.

* 1st section: A list where you can choose the category you want to use. This is where the focus is placed each time you launch the plugin.

You can navigate this list using the up and down arrow keys.

* 2nd section: The area containing the content of the selected category.

This area changes depending on the category. A description of the categories follows.

You can access the categories using keyboard shortcuts or by pressing Tab.

* 3rd section: This section contains an edit box that will activate when an action is performed, providing the user with information about what is happening. A progress bar will also be displayed for all actions.

It also includes buttons that allow you to interact depending on what happens after the action is performed, such as a Close button which will close the plugin.

When no action is in progress, the plugin can be closed with Escape, Alt+F4, or by pressing Tab to the Close button.

## Plugin Packer

If we select this category, a Tab key will take us to a list of all installed plugins, regardless of whether they are enabled, disabled, or incompatible.

We can also quickly navigate this list with Alt+L. In this list, we can select, using the spacebar, all the plugins we want to back up to a directory of our choice.

Each plugin will be generated with its name, version, and the identifying suffix "_gen". These generated plugins can be installed with NVDA without any issues.

A Tab key will take us to a button called "Select," or we can quickly access it with Alt+S. Clicking this button will open a menu allowing us to quickly select or deselect all the plugins.

A Tab key will take us to the "Generate" button, or we can quickly access it with Alt+G. If we click this button and have at least one plugin selected, a window will open allowing us to choose the directory where we want to save the selected plugin(s).

Once you select the directory and click OK, the plugin generation process will begin. A read-only window will display information along with a progress bar showing the percentage completed. The Close button, as well as the rest of the interface, will be disabled until the plugin generation process is complete.

Once the process is finished, you will be informed whether everything was successful or if there were any problems. If you then press Tab, you can choose to Accept (Alt+A), Cancel (Alt+C), or close the interface.

The Accept and Cancel buttons will appear depending on the outcome of the process.

To generate the plugins, at least one must be selected; otherwise, you will be notified with an explanatory message.

## Multi-Installer

This category allows you to select a directory containing your plugins and install them all at once.

When we enter this category, we'll see a button called "Select a directory with add-ons to install..." or the shortcut (Alt+S). Clicking it will open a window where we can choose the directory containing add-ons.

The rest of the interface in this category is disabled until we choose a directory.

Once we choose a directory, the focus will shift to a read-only box where we'll be informed of what's happening while the scan for add-ons is underway. We'll also receive information from the progress bar.

Once the scan is complete, we'll be notified if there were any problems and how to proceed. It's worth noting that it will only accept add-ons that comply with the NVDA API we have installed, discarding any incompatible or corrupted add-ons.

Once the scan is complete, if it found any add-ons...Select the elements and click OK. This will activate the list with the names of the plugins found in that directory.

You can quickly access this list with (Alt+L). In this list, you can select as many plugins as you want by selecting them with a space.

If you press Tab, you'll find the same Selection button as on the Plugin Bundlers screen, which I won't explain since it serves the same purpose.

If you press Tab again, you'll find the Install button or quick access (Alt+I).

If you have at least one plugin selected and click this button, the plugin will be installed, either individually or in groups, without displaying the standard NVDA installation window. This speeds up the plugin installation process.

It's worth noting that this step also includes safeguards such as API verification, plugin integrity checks, and other internal NVDA security measures. All of this is to ensure the best possible performance for your reader.

When you click the Install button, the focus will shift to the read-only window, where you'll see information about what the add-in is doing.

Similarly, when it finishes, you'll be informed whether everything was successful, if any add-ins failed to install, or if there were any errors.

Depending on what happened, you'll see an Accept or Cancel button along with a Close button.

If you see the Accept button, it means NVDA has installed an add-in and needs to restart to apply the changes. Clicking it will restart NVDA, and the add-in(s) will be installed.

If you don't accept and close the window, you won't be able to use the add-in again until you restart NVDA. This is a safeguard to prevent duplicate actions.

If, on the other hand, there were errors and only the Cancel button appears, you can click it to return to the interface and perform other actions.

### WARNING

This category is implemented to expedite add-in installation, but misuse—installing add-ins indiscriminately—can lead to reader malfunction. It is the user's responsibility to use it properly.

## Uninstall Add-ons

This category allows us to uninstall add-ons quickly and easily.

We can choose any of the installed add-ons from the list. We can select them using the spacebar. To quickly go to the list, press Alt+L.

We also have the Selection button (Alt+S), which performs the same function as in the previous categories and will not be explained again.

If we press Tab, we will find the Uninstall button or the shortcut (Alt+D). If we press it and have one or more add-ons selected, it will focus on the read-only field and inform us of what it is doing.

We will also be informed via the progress bar.

Once finished, it will inform us of the result, and as in the Multi-Installer category, we will be given the OK button, informing us that NVDA needs to be restarted, or the Cancel button, informing us that something went wrong, and the Close button.

Remember that if you close this category without restarting the add-on, it will not be usable again until NVDA restarts.

### Warning

Uninstalling add-ons once you click the Uninstall button is irreversible. Therefore, it's advisable to ensure you know where to find the removed add-ons in case you wish to reinstall them. Also, if the add-on contains data in its own directory, that data will be deleted.

It's generally not good practice, and NVDA does not recommend, for add-ons to store data in their own directory. However, this is ultimately the decision of the add-on developer.

Therefore, I reiterate: use this category at your own risk.

## Enable/Disable Add-ons

This category allows you to enable or disable add-ons in bulk.

If we enter this category, we'll see a list of enabled add-ons. We can quickly access this list with (Alt+L). We can select the add-ons we want to disable using the spacebar.

If we have disabled add-ons, we'll see a second list of them. We can quickly switch between lists with (Alt+L). In this list of disabled add-ons, we can also select the ones we want to enable using the spacebar.

We can select add-ons in both lists, keeping in mind that the action will be reversed: selecting add-ons in the enabled list will disable them, and enabling add-ons in the disabled list.

This category also has a selection button, but with a slight difference: when we click it, it will open a submenu for each list, allowing us to select or deselect all items in the selected list.Let's choose.

If we press Tab, we'll find the Process button or the shortcut (Alt+P). Clicking it will bring the focus to the read-only box and inform us of what it's doing.

Once the action is complete, the same thing will happen as in the previous categories, informing us and activating the corresponding buttons.

I'll remind you again that if the action is successful and we don't restart, the plugin won't be usable until NVDA is restarted.

## Manifest Modifier

In this category, we can change the manifest to make plugins compatible with the NVDA API. We can change the manifest for installed plugins or plugins that we have in an NVDA plugins file.

Currently, according to the latest NVDA policy, and until further changes, developers will have to change the version number each year with the first NVDA release to match their manifest with the NVDA version.

Some developers will do it immediately, others will take their time, and still others simply won't, either due to abandoning plugins or for any other reason.

In this last case, we'll have to manually change the `lastTestedNVDAVersion` property, and if we have many plugins, we'll waste time. Furthermore, it's not a task for all users, as there are many different user levels.

Also, if we want to test betas and release candidates, we'll have to change this parameter in the manifests; otherwise, we won't be able to install the plugin.

NVDA is a constantly evolving reader, so many plugins fall by the wayside due to a lack of development and a failure to adapt to the changes that NVDA brings in its evolution.

This means that changing the date in the manifests solves a temporary problem, allowing us to continue using those plugins that aren't updated or whose developers are slow to update them. However, some plugins won't be fixed simply by changing the manifest; they may require internal modifications to adapt to new versions. In such cases, the plugin will break, and the only solution will be to contact the plugin's author.

I highly recommend updating any plugins that are released with the latest manifest changes, even if you've already changed the date using this tool. These plugins may include other modifications made by the developer in addition to the manifest update.

Once you access this category, you'll see a list of all installed plugins along with their API versions. You can quickly access this list with (Alt+L). You can select the plugins whose manifests you want to change by clicking on them, and you can select as many as you like.

If you press Tab, you'll see three dropdown menus:

* Select Major Version: This dropdown menu must match the date of the NVDA version you're using.

* Select Minor Version: Leaving it at 1 is sufficient; however, I've included the four versions released annually in case there are any changes. (Anything can happen)

* Select a revision: In this combo box, leaving it at 0 is sufficient; however, I've also included up to 9 just in case.

If we press Tab, we'll see the Selection button again, which will allow us to select or deselect all the plugins in the list.

If we press Tab again, we'll reach the Process button, or we can access it quickly with (Alt+P).

Clicking this button will display a menu with the following options:

* Process installed plugins: If we choose this option, the process of changing the manifest for the plugins we have installed and selected will begin. It will be changed according to what we selected in the Major Version, Minor Version, and Revision combo boxes.

* Process a plugin file: If we choose this option, an Open File window will open where we'll have to choose the plugin file whose manifest we want to change. Note that we must first select the Major Version, Minor Version, and Revision for the changes to be applied.

If we choose to change the manifest to a file and the process is successful, another plugin with the same name but with the identifying suffix “_gen_modify_manifest” will be generated in the plugin's source directory. This will be the one containing the modified manifest so it can be used.

With either option, the focus will remain on the read-only window, and we will be notified of what happens.

The behavior will be the same as in the previous categories, with the OK and Cancel buttons.

Remember that if we choose a plugin file, we must first change the major, minor, and revision version dropdown menus so that the manifest settings are applied to the chosen file.

### Warning

The use of this utility and its results are the sole responsibility of the end user.

## DocumentPlugin Documentation

In this category, and given that some people find it difficult to access plugin documentation, we can do just that: consult the documentation that the authors have written to explain how to use the plugins.

In this category, you'll find a list with quick access (Alt+L) that displays all plugins with documentation, excluding those that, for whatever reason, lack documentation.

If you press Tab, you'll find a button called "Open Plugin Documentation" or quick access (Alt+A). Clicking or selecting this button from the list will open the documentation for the selected plugin in your default browser.

# Translators and Contributors:

If you would like to contribute translations, you can do so through the plugin's GitHub repository or by sending an email to xebolax@gmail.com.

* English: Dragan Ratkovich (automatic translation documentation)
* Turkish: umut korkmaz
* French: Rémy Ruiz
* Arabic: Wafiq Taher
* German: Moritz Wolfart
* Russian: Valentin Kupriyanov (Russian community NVDA.RU)
* Italian: Leonardo Marenda
* Ukrainian: Vova Mobile

# Changelog

## Update Information:

This plugin will follow the following update path:

Only major.minor versions (e.g., v3.1) are listed in this history.

Major.minor.x versions (e.g., v3.1.2) are translation updates.

Changes to the plugin will be reflected in this section, explaining the new features.

The main document will not be modified; it is intended as a user guide.

Users are responsible for reviewing this section to stay informed of any changes.

## Version 1.5

* Close NVDA when it freezes.

This new option comes without an interface or assigned shortcut.

To use it, go to Input Gestures / NVDA Plug-ins Utilities / Close NVDA when it freezes and assign a key combination.

Pressing these keys will close NVDA.

This is useful when NVDA freezes.

There is a plugin called Kill NVDA that closes NVDA.

The difference between the Kill NVDA plugin and this built-in function in NVDA Plug-ins Utilities is that the former uses system tools, while this one uses direct calls to the Windows kernel, making it more robust and reliable.

## Version 1.4

* API 2023 compatibility

## Version 1.3

* An error in generating plugins has been corrected.

The last version included the __pycache__ folder generated by NVDA. In this version, the generated plugin will be the same as the one distributed by the developer, excluding the __pycache__ folder from the directory branch.

## Version 1.2

* Critical backup errors have been corrected.

## Version 1.1

* Errors have been corrected.

* The ability to create and restore backups has been added.

There is now a new section called Create/Restore Backups.

This section will display a list of available backup options.

The options that can be saved in a backup in this version are:

* Dictionaries directory (\speechDicts)
* Profiles directory (\profiles)
* Scratchpad directory (\scratchpad)
* Profile Triggers configuration file (profileTriggers.ini)
* Input Gestures configuration file (gestures.ini)
* NVDA configuration file (nvda.ini)

The list will only show items present in your NVDA backup, as well as directories that contain content.

For example, if the profiles directory is empty, it will not allow you to create a backup.

You will need to select at least one item from the list to create the backup.

If you press Tab, you will find two buttons:

* Create backup

Clicking this button will open a standard Windows save dialog box prompting you to enter the name of your backup and the location where you want to save it.

When you click Save, the backup will begin, and the read-only status box will tell you the result: whether everything went well or if errors occurred.

* Restore Backup

When you click this button, a standard Windows window will open to open a backup file. You'll need to locate the backup file and click Open.

Once the file is open, a window will display the backup's contents. This window will show a list from which you can select the items you want to restore.

When you're ready, click Restore, and the status box will inform you whether the restoration was successful or if there were any problems.

WARNING:

When you restore an item from NVDA, it will be necessary to restart NVDA. Therefore, any actions you take in NVDA Plug-In Utilities will be affected.The consequence will be a restart of NVDA, regardless of whether you press OK, Cancel, Close, Escape, or Alt+F4.

If an error occurs while restoring multiple items, even restoring just one item will still cause NVDA to restart.

## Version 1.0

* Initial release.

The old Addon Packer has been rewritten from scratch, along with the addition of new features.

The addon is renamed NVDA Addon Utilities but retains its internal name (addonPackager) used by NVDA.

With the release of this version, the cricricri addon will no longer be supported, as this addon already includes the manifest changes.
