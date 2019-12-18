`soda` is a Debian GNU/Linux 9.11 virtual machine running on `minifridge`. It is accessible by anyone with a csua account by logging via ssh to `soda.berkeley.edu`. [How to log in to Soda][soda-login]

Soda provides some services to csua members:

* [Web page hosting][web-hosting]
* GNU/Linux shell (bash, zsh, tcsh)
  * Development environment
    * gcc, make, Python 3.8, Ruby, Nodejs
    * TCP Ports 8000-8999 open for development
* Email forwarding and sending
  * Emails sent to `$USER@csua.berkeley.edu` get forwarded according to your `~/.forward` file
  * Send emails using your preferred email client/mail user agent (MUA)
    * mutt, mailx are installed
* MOTD - `/etc/motd` is world-editable. Go wild with it

[soda-login]: https://github.com/CSUA/csua-utils/wiki/How-to-Log-in-to-Soda
[web-hosting]: https://github.com/CSUA/csua-utils/wiki/How-to-Publish-your-own-CSUA-Webpage
