All of the steps below work on Windows 10 and 11, the operating systems on the Hackbots team laptops.  They can also be run at home on a home laptop or desktop.  For a computer that will not be used to drive a robot, only the following are needed (see [Software We Track](https://github.com/hackbots-3414/Programming_Help/wiki/Software-We-Track)):
* Git Bash (Windows, for Linux and Mac, install git from your distribution's software center or download from [https://git-scm.com/](https://git-scm.com/))
* WPILib (download VS Code via the WPILib installer)
* NavX (may prompt you to install a computer-wide Java 8 for using NavX calibration tools, don't need this for "just programming")
* CTRE TalonSRX / TalonFX / Phoenix Tuner for Pneumatics and PDP


# Laptop Setup
1. Ensure all Software We Track is current
1. Setup a directory on your laptop to work from

# Git and GitHub
## Copy the Preseason repository URL
**Make sure Mr. Z or another Programming Mentor has added you to the Members team within GitHub.**  Anyone can clone our repositories, but only members of Members can push commits and open Pull Requests.

1. Open a web browser to [https://github.com/hackbots-3414](https://github.com/hackbots-3414)
1. Locate and click into the 20xx-Preseason repository for your year
1. Look for the big green `<> Code` button and click it
1. Verify the HTTPS tab is highlighted, then click the double rectangle (copy) button to copy the repository's URL into your copy buffer

## Clone the repo with Git Bash (or git on Linux and Mac)
1. Open Git Bash
1. Get to your work folder.  At the prompt, type: `cd ~/code/your_folder` replacing your_folder with your actual folder name (e.g. mrZ)
1. Clone the Preseason git repository by typing: `git clone _url_` replacing `_url_` by right-click (or shift-insert) pasting the URL you copied earlier
1. Change directory to your newly-cloned repo directory: `cd 20xx-Preseason` replacing 20xx-Preseason with the correct directory name.  Note that you may only need to type `cd <tab>` if you just created your personal code folder.

## Get to know git
When you cloned the repository (repo for short), you got a complete copy of the remote (in GitHub).  In class, we'll have some example tasks to help you get familiar with using git for versioning files and working as a team.  

Crucial commands:
* Create a new branch (run this before starting a new feature or defect fix:) `git checkout -b _your_name_feature_name_` replacing `_your_name_` with your name and `_feature_name_` with something describing your feature / fix
* Stage your code in prep for a commit: `git add _file_` replacing `_file_` with the path or file you wish to stage
* Commit your code: `git commit -m "comment about the change"` using a comment that will help you or someone else know what you did between the ""
* Push all your commits to GitHub since your last push: `git push` (note that git may complain about your branch needing to be registered, if it does, copy, paste, and run the command it tells you to, this will only need to be done once)
* Refresh your git repo: `git fetch`


