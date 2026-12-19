# Project-SecondBrain
Project SecondBrain: Video Documentation
By FinneyCent. A reference doc for the YouTube video. Use it for facts and steps; write the script in your own words.
What it is
Project SecondBrain is a personal knowledge system. Notes are written in Obsidian, synced between devices with Dropbox, summarized by a Python script into daily briefs, and explored through an AI assistant named Hagrid.
Goal: one place for projects, class notes, DND sessions, tech ideas, and video scripts, so nothing gets lost and each morning starts with a short brief.
The pieces
Piece	Job
Obsidian	Where the notes are written (plain Markdown files in a vault folder)
Dropbox	Syncs the vault between devices
FolderSync (Android)	Copies the Dropbox folder to a normal phone folder so Obsidian can open it
hagrid.py	Python script that reads the vault and writes a morning brief and an end-of-day summary
Claude Project: Hagrid	The AI assistant, built from three files and connected to Dropbox
Dropbox plugin for Claude	Lets Hagrid read the notes in the vault
How the data flows
1.  Write a note in Obsidian on the phone or computer.
2.  Dropbox (and FolderSync on the phone) syncs it everywhere.
3.  hagrid.py reads the vault and writes a brief into the Briefs folder.
4.  The brief syncs back out to every device.
5.  In the Hagrid project, ask questions about the notes and the brief.
The vault layout
SecondBrain/
  Projects/
  Classes/
  DND/
  Daily/
  Scripts/      video scripts, with status lines
  Hagrid/       hagrid.py, USER.md, IDENTITY.md, SOUL.md
  Briefs/       made by the script
The tag system
Put a tag on any line in any note. The script collects those lines into the brief.
Tag	Section in the brief
#projects	Projects
#tech	Tech ideas
#video	Video ideas and tasks
#edu	Classes
#DND	DND
#day	Daily
Video status board: in any note in the Scripts folder, add a line like status: scripting. Anything not marked done shows up under Active video scripts. Suggested statuses: idea, scripting, filming, editing, done.
Meet Hagrid
Hagrid is a Claude Project defined by three files:
• USER.md: who I am, my interests, my projects, how I learn.
• IDENTITY.md: what Hagrid is and what it does.
• SOUL.md: how Hagrid talks and the rules it follows.
Hagrid’s rules
• Casual and very blunt.
• Never writes my essays. It gives sentence starters and topic ideas instead.
• Never gives answers to history, algebra, or science problems. It helps me work them out.
• Keeps the morning brief short and flags safety risks on building projects.
Demo ideas for the video
• Ask Hagrid to find a project note and give the next step.
• Ask Hagrid for an algebra answer and show it coaching instead.
• Open a morning brief made by the script.
Build timeline (what I actually did)
1.  Interviewed with Claude to decide what the system should do and write the three Hagrid files.
2.  Set up Obsidian and a vault with the folders above.
3.  Turned on Linux on the Chromebook and ran the first script test.
4.  Rewrote the script to sort by tags instead of folders.
5.  Moved the vault into Dropbox so it could sync.
6.  Set up FolderSync on the phone and gave it file access in Android settings.
7.  Connected Dropbox to Claude with the plugin and tested Hagrid on my notes.
8.  Next up: the Windows PC with Task Scheduler, set to run at log-on.
Problems I hit and how I fixed them
• Two SecondBrain folders. Two copies made the commands fail. Fix: keep only one vault, and check with ls.
• Wrong username in a path. One extra letter broke a command. Fix: run whoami and copy it exactly, or use ~.
• Dropbox shows no window on Linux. It runs in the background from the terminal window. Fix: keep that window open, and ignore the harmless accessibility warning.
• Obsidian can’t open the Dropbox folder on the phone. Fix: FolderSync copies it to a normal folder.
• FolderSync permission error on a Samsung phone. Fix: Settings, Apps, three dots, Special access, All files access, turn on FolderSync.
• A 12-hour sync is too slow. Fix: change the schedule to about 15 minutes.
• Cron can’t run on a computer that’s off. Fix: on the PC, run the script at log-on.
Commands to show on screen
Show these in the terminal. Use test notes and fake names only.
python3 ~/Dropbox/SecondBrain/Hagrid/hagrid.py morning
python3 ~/Dropbox/SecondBrain/Hagrid/hagrid.py evening
Privacy checklist before filming
• Don’t show the Linux username in the terminal prompt. Crop or blur it, or make a test user.
• Don’t show the Dropbox sign-in page, account email, or any links with codes in them.
• Use fake project notes, not real ones about family, address, or school.
• Don’t show API keys or passwords (none are used in this setup).
• Ask a parent to look over the video and the channel settings before posting.
Suggested video segments
This is a structure, not a script. Fill in the words yourself.
1.  Hook: what the system does in one sentence, and a quick look at the finished brief.
2.  The problem: why notes get lost across classes, DND, and projects.
3.  The setup: a quick tour of the vault, the tags, and the Hagrid files.
4.  The demo: write a note, run the script, ask Hagrid a question.
5.  What went wrong: two or three of the problems above.
6.  What’s next: PC automation and more features.
7.  Outro: call to action.
B-roll ideas: typing a tagged line, the brief appearing in Obsidian, the sync icon on the phone, Hagrid refusing to give an answer.
Future ideas
• Run the script at log-on on the Windows PC with Task Scheduler.
• Add a #video status board view to the morning brief (done in version 0.3).
• Try a paid Claude scheduled task for a cloud-run brief, with a parent’s okay.
 
