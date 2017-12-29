<blockquote class="twitter-tweet" data-lang="ru"><p lang="en" dir="ltr">About six years without any bug tracker in the OpenBSD project. Because all bug trackers sucks.  <a href="https://t.co/43f1Q8hwbW">https://t.co/43f1Q8hwbW</a></p>&mdash; Sergey Bronnikov (@estet) <a href="https://twitter.com/estet/status/798209127948304384">14 ноября 2016 г.</a></blockquote>

### Pain with bugtrackers in other opensource projects

- [NetBSD](https://wiki.netbsd.org/bugtracking/)
- [DebBugs](https://en.wikipedia.org/wiki/Debbugs)
- [A bug tracker for PostgreSQL?](https://lwn.net/Articles/660468/)

I have dig into a [series of interview](http://bronevichok.ru/blog/tags/interview.html) with leaders of other
opensource projects and took a look on the answers to a simple question: *Who is responsible in tracking of bugs in opensource projects?*

- [Wine](http://bronevichok.ru/blog/2014/09/23/testing-of-wine.html):

> We use [Bugzilla](https://bugs.winehq.org). It’s managed by volunteers from our
> community. We have a good team of bugzilla volunteers who do a great job of
> massaging the bug reports to make them useful for developers. This is
> especially important since in most cases developers do not have access to the
> original Windows application, so they cannot reproduce the bug themselves.

- [Python](http://bronevichok.ru/blog/2014/09/01/testing-of-python.html):

> Everyone and no one. As a group we try to track bugs, but no one individual owns it.

- [ReactOS](http://bronevichok.ru/blog/2015/04/16/testing-of-reactos.html):

> Каждый разработчик забирает те баги, которые ему хочется. Полная свобода
> действий. Triage решается на ежемесячном собрании всех разработчиков. Если
> возникают разногласия - проводим голосование, и простым большинством принимаем решения.

- [Ubuntu](http://bronevichok.ru/blog/2015/01/21/testing-of-ubuntu.html):

> We have a wonderful group of community members who help keep bugs triaged on
> Launchpad. You can find out more about the triage work and team (and even pitch in!)
> [here](https://wiki.ubuntu.com/HelpingWithBugs).

### OpenBSD bugtracker tips

- Subscribe to all tickets https://www.fossil-scm.org/xfer/help?cmd=rss
- Subscribe to specific updates https://www.fossil-scm.org/xfer/help?cmd=rss
- Manage tickets using CLI https://www.fossil-scm.org/xfer/help?cmd=ticket