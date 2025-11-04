# <p align="center">Advanced-Troubleshooting-with-locate-amp-find

<img align="right" src="https://visitor-badge.laobi.icu/badge?page_id=noetovar5.Advanced-Troubleshooting-with-locate-amp-find
"/>
<p align="center"> Advanced-Troubleshooting-with-locate-amp-find


<p align="center">
  <a href="https://www.linkedin.com/posts/noe-tovar-mba_advanced-troubleshooting-with-locate-amp-activity-7388404935857590272-s7Ez?utm_source=share&utm_medium=member_desktop&rcm=ACoAAAIcqoIB6U5VUvU6idE-fRlySmTZMPpthTo">
    <img src="https://skillicons.dev/icons?i=linkedin" />
  </a>
</p>
Lets pretend that at 08:37 this morning, my production Ubuntu web server (hosting a small e-commerce site) stopped accepting orders. Lets pretend it was my books.tovartech.org webstore, well you know i will be in panic mode if that site goes down, lol. 

To be honest and on a serious note i have multi monitors and warning that ping me on my phone is that particular site goes down as that is my most important site. I digress lets get back to the lecture, So in this case Monitoring would have pinged me with “disk usage critical” and Nginx began returning 502 errors. SSH still worked, but / was 100% full. Because a full disk can cascade into all kinds of failures (temp files, sockets, journald writes, DB writes), my top priority was to free space fast and figure out which logs or files exploded in size.

I suspected a misconfigured app logger or a noisy dependency—maybe a debug flag turned on in production—filling logs under /var/log or inside the app’s tree (e.g., /srv/app, /opt/service, or a container bind mount).

I used locate for fast “where might this be?” reconnaissance, then find for precise, real-time targeting of the biggest, most recent offenders. This two-step pattern is the core of today’s lesson.

Why locate first? locate queries a prebuilt index (via updatedb) and is typically much faster for broad name-based searches (e.g., “where are all error.log files on this host?”). It’s ideal when you know—or can guess—the name patterns but not the exact path. By contrast, find walks the filesystem live and can filter on size, time, ownership, and more, and even take actions (-exec)—perfect for up-to-the-minute, targeted triage. (Unix & Linux Stack Exchange)
Note on modern distros: Many systems now ship plocate (a faster, drop-in replacement for mlocate)—Ubuntu 22.04+ replaces mlocate with plocate by default. Your locate will still work; it’s just backed by plocate. (Ask Ubuntu)
Step-by-step: my triage playbook
0) First, get a quick disk view
df -hT /
sudo du -xh /var/log | sort -h | tail -20 
df shows the filesystem and mount type; du quickly hints if /var/log is the culprit.

1) Recon with locate (fast name hunting)
I start broad to find likely log paths by name pattern:

# If locate returns nothing, refresh the database first:
sudo updatedb    # (or the system's scheduled job updates it automatically) 
locate error.log
locate -i '*error*.log'
locate -i 'nginx*access*' 'nginx*error*'
locate -i '*app*log*' | head -50 
-i ignores case.
This tells me “what exists per the last index update,” which is great for mapping the battlefield quickly. If I just created or rotated a file seconds ago, locate may not know yet—another reason to follow with find. (Vultr Docs)

How locate works: It searches a periodically updated database maintained by updatedb. That’s why it’s blazing fast but can be out of date until the next update. Many distros run updatedb automatically via cron or a systemd timer. You can force a refresh with sudo updatedb. (Vultr Docs)
On newer systems: If you install mlocate, you’ll often get plocate behind the scenes (same locate interface, faster index/search). (Ask Ubuntu)
2) Precision with find (live, accurate, and filterable)
Now I want what’s truly big and recently modified right now. find shines here.

Find large, recent logs under system log roots:

sudo find /var/log -type f -name '*.log' -mtime -1 -size +50M -printf '%TY-%Tm-%Td %TH:%TM %p %k KB\n' | sort 
-mtime -1 ⇒ modified in the last 24 hours.
-size +50M ⇒ files larger than 50 MB.
-printf prints timestamp, path, and size; this makes triage readable. Because find walks the filesystem in real time, it catches files created moments ago—exactly what I need during an incident. (LinuxConfig)

Broaden the search to the app directory (adjust paths to your service):

sudo find /srv/app -type f \( -name '*.log' -o -name '*.out' -o -name '*.err' \) \
  -mmin -120 -size +10M -printf '%TY-%Tm-%Td %TH:%TM %p %k KB\n' | sort 
-mmin -120 focuses on the last 2 hours—handy when the incident started “this morning.”

Exclude noisy or irrelevant paths (like node_modules or cache):

sudo find /srv/app -path /srv/app/node_modules -prune -o \
  -type f -name '*.log' -size +10M -print 
-prune prevents descending into certain directories—essential when trees are huge.

Check rotated and compressed logs too Many systems rotate to .1, .2.gz, etc. find sees the files; to content-search the compressed ones you’d add tools like zgrep, but for file discovery and sizing, find is enough. Rotation specifics vary (e.g., logrotate policies live in /etc/logrotate.d/ and /etc/logrotate.conf). (Better Stack)

3) Confirm the culprit and free space (safely)
Once I identify a runaway file, I’ll peek at the tail to confirm continuous spam:

sudo tail -n 100 -f /srv/app/logs/app-error.log 
If it’s spewing a repeating stack trace or WARN line, I’ll mitigate:

Quick space relief (without killing the process):
If the app holds the log file handle open After truncation, some frameworks keep writing (good). If a file was deleted while open, space isn’t freed until the process restarts. Use lsof +L1 to spot deleted-but-held files and restart the offending service (beyond today’s focus, but worth knowing).

4) Find the root cause (hunt configs with locate + find)
Now I need to know why logs exploded—usually a config flip to DEBUG or a chatty module.

Use locate to find logger configs fast by common names:
Use find to live-search within a bounded area:

5) Verify log rotation and policies
If logs aren’t rotating properly, they’ll grow forever.

See policy locations and examples:
If needed, run a dry run:

Why and when I choose each tool
locate (backed by mlocate/plocate): I use it for lightning-fast name lookups when I’m not sure where a thing lives across the whole machine: “Where are any error.log files?”, “Where do we keep log4j2.xml?”, “Where are Nginx confs?”. It’s instantaneous because it searches an index built by updatedb. But it might miss brand-new files until the next index update (I can sudo updatedb if I need the latest snapshot right now). (Vultr Docs)
find: I reach for it when I need truth-as-of-now or more than just a filename: biggest files, files changed recently, owned by a certain user, with specific permissions, and especially when I want to take action (-exec, -delete, -ls, -printf). It’s the scalpel for precise, current state. (LinuxConfig)
Modern note: On many current systems, plocate has replaced mlocate under the hood, improving speed/efficiency while keeping the locate interface the same. (Ask Ubuntu)

Hands-on lab: practice the incident
Lab setup (safe sandbox): Use an Ubuntu/RHEL test VM or WSL. Create fake logs and a “runaway” log to simulate the outage.
Create directories and logs

mkdir -p ~/lab/app/logs ~/lab/other/logs
dd if=/dev/zero of=~/lab/app/logs/app-error.log bs=1M count=120 2>/dev/null
dd if=/dev/zero of=~/lab/other/logs/other.log   bs=1M count=30  2>/dev/null
touch ~/lab/app/logs/debug.log 
Index and locate (simulate mapping fast)

sudo updatedb         # refresh the locate database (if needed)
locate -i '*app*log*'
locate -i 'debug.log' 
Observe how locate instantly finds paths by name (post-index). (Vultr Docs)

Live precision with find

find ~/lab -type f -name '*.log' -size +50M -printf '%p %k KB\n'
find ~/lab -type f -name '*.log' -mmin -10 -printf '%TY-%Tm-%Td %TH:%TM %p\n' 
Note how find filters by size/time now.

Exclude noisy subtrees and format results

find ~/lab -path ~/lab/other -prune -o -type f -name '*.log' -print
find ~/lab -type f -name '*.log' -printf '%h %f %s\n' | column -t 
Take action safely

# Compress logs bigger than 50MB (demo action):
find ~/lab -type f -name '*.log' -size +50M -exec gzip -9 {} \;
# List the compressed results:
find ~/lab -type f -name '*.gz' -print 
In production, I’m careful with actions—often I start with -print and only add -exec when I’m sure the match set is correct.

Simulate rotation awareness Skim your system’s logrotate config:

sudo grep -R --line-number '' /etc/logrotate.d | head -20
sudo cat /etc/logrotate.conf 
This builds intuition for where rotation is defined and why “logs keep growing.” (Better Stack)

Expert takeaways (what seasoned admins recommend)
Use locate for speed when you’re hunting by name across the entire machine; accept that it’s “near-real-time,” not live, because it reads a database refreshed by updatedb. If you need the very latest, run sudo updatedb first. (Vultr Docs)
Use find for precision and actions—filter by size/time/owner/perm/path and then -exec your next step. It’s slower because it walks the tree, but it’s authoritative and scriptable. (LinuxConfig)
Know your platform: on Ubuntu 22.04+ and many modern distros, plocate backs locate for faster searches with the same CLI. (Ask Ubuntu)
Understand log rotation policies so your fix sticks—verify /etc/logrotate.d/* and /etc/logrotate.conf, and dry-run with logrotate -dv. (Better Stack)

Quick reference (copy/paste)
Fast, by name anywhere (index-backed):
Big & recent logs right now (live):
In app tree; exclude heavy subdir:
Take action (example: compress >50MB):

Post-incident hardening checklist
Fix logger levels (DEBUG → INFO/WARN) in your app config. Use locate to discover likely config files quickly. (Unix & Linux Stack Exchange)
Confirm log rotation exists and is sane (frequency, rotate count, compression). Dry-run logrotate. (Better Stack)
Add a monitoring alert for “log grew > N MB in M minutes” to catch this earlier next time.
