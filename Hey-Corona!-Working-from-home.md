Dear Team

Due to corona, there <s>might be</s> is now  the case that the lab is forced to work remotely from home.

Because science is inherently project-based, and projects are funded with fixed durations, losing productivity can often not be offset.
Therefore i assume everyone is interested to keep their productivity high. Consider the following ideas for preparations:

## Presence in the lab until 04.05.2020

Until further notice, we will **carry out our tasks in home office as far as possible**. On the part of the clinic and faculty management, all business trips to Germany and abroad are strictly prohibited; even business trips that have already been approved should no longer be undertaken. All experiments on subjects and patients will be postponed until further notice.

If tasks have to be carried out in the office/laboratory (e.g. preparation of experiments/measurements, programming of devices etc.), this is still possible. However, try to organize this in such a way that more than one person does not stay in the same room for a longer period of time. Please make sure that there is appropriate regular ventilation and disinfection. Please wash your hands thoroughly before and after using all equipment in the office and laboratory. Please coordinate internally who wants to use which rooms and for how long. However, if someone has a cough or a cold, has been in risk areas or has contact with people who have been there, please do not come into the office/laboratory.

## Home based environment

Even when you work remotely, workplace safety and health is important. Try to set up your environment so your display is orthogonal to a window, to minimize stress on the eyes.
Make sufficient space, keep fresh air coming in, take breaks and select a good chair.
Consider the following suggestions: https://blog.hubspot.com/marketing/productivity-tips-working-from-home

## Communication

There is email, but that is not good for chats, questions or meetings. Instead, rely on our slack channels:
- chats https://app.slack.com/client/TQ1ECGRKN/DQ1U98JPP
- video calls (supported on chrome or the standalone desktop app): https://slack.com/intl/en-de/help/articles/115003498363-Slack-Calls--the-basics#get-started

## Direct Remote Access

Everyone using Linux on their work PC can log in remotely from home via ssh: https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-18-04/
This gives you access to a terminal to your work PC as if you would be standing in front of it.
If you want processes you started in a remote session to keep running even after you logged out, or check on them after you login, you can use screen:
https://linuxize.com/post/how-to-use-linux-screen/
https://www.heise.de/ix/artikel/Lebensversicherung-506716.html

It is also possible to remote mount your work PC as if it were a regular harddrive via sshfs
Consider the following how-to on setting up sshfs  (we do not recommend editing /etc/fstab though):
https://www.digitalocean.com/community/tutorials/how-to-use-sshfs-to-mount-remote-file-systems-over-ssh

Using X2go you can open a window, but the login will be a separate session. This has two major advantages: 1) Your pc is not unlocked locally and sessions keep running until you explicitly terminate them. X2go website: https://wiki.x2go.org/doku.php

## Indirect Remote Access

If all of this is too technical, or you miss a GUI, you can use the free versions of e.g.
- AnyDesk https://anydesk.com/de
- TeamViewer https://www.teamviewer.com/de/produkte/teamviewer/

## Repositories

Obviously, there is also the option to push/pull your code via Github, allowing you to keep home and work versions more or less in sync.
This should not be done for binary files, so do not load raw data on Github! Keep repos limited to source code as much as possible.
Also, make sure the repository you use has the appropriate privacy level.

You can also set up a remote git repo on a USB-stick, in case your internet speed at home is inadequate.
https://stackoverflow.com/questions/43569757/how-to-use-usb-drive-as-remote

## Web-based Editors

If you are primarily working on documents, there are also the following browser based options:
- Github Editor https://help.github.com/en/github/managing-files-in-a-repository/editing-files-in-your-repository
- OpenLatex https://de.overleaf.com/
- Office 365, licensed by our university https://uni-tuebingen.de/einrichtungen/zentrum-fuer-datenverarbeitung/dienstleistungen/clientdienste/software/microsoft-office-365/
    This also gives you access to 1TB on OneDrive and Word Online etc as long as your contract runs. Therefore, don't keep private stuff on it.
    Just be aware that MS is a hellhole in regard to differentiating between personal and work accounts. If you already have a private account, expect a challenge.
    You can only use the campus agreement with your work-email, and have to set up a completely new account, and even then, logging in might not work correctly due to cookies etc. Tread with caution.
 
## Mobile Data Storage Devices

A sensible approach is using USB-sticks or a mobile HDD for larger data files. If you need one, check by at my office.
If you plan to take data home, we have to consider data privacy. A technically easy solution would be password-protected zip-files: https://www.techadvisor.co.uk/how-to/security/how-password-protect-zip-files-3680791/
If you need to transport data on an external hard drive and don't know how to encrypt it:
The following solution is very convenient https://www.howtogeek.com/115955/how-to-quickly-encrypt-removable-storage-devices-with-ubuntu/

Yet, storing data outside of the lab has legal ramifications, so please have a 1:1 chat with me first, and prepare a short signed statement, which data you need and why this is necessary.

## Lack of PC at home

If you do not have a PC at home, please get by my office and we can decide together whether the lease of one of our laptops could be a solution for you.
