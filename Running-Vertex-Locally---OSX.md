I’m not sure if this interests either of you (and I’m cc’ing Jeanne and Kirk so they have the info handy for posterity’s sake) but if you have an interest in running vertex locally on OS X, it was a lot less painful this time around than I remember it being previously. The major benefit here is that it loads SOOOOOO much faster, even a full, fresh reload. And if your current workflow involves working on files on vertex-dev or wherever, I usually find it marginally more comfortable to work locally. If you don’t care, ignore this.

Anyhow, if it’s of interest, here are the steps I took to make it happen. They’re just ordered by what I ran into as I went along. Pretty much just a bunch of dependencies, but there was an Xcode issue in there as well, where a certain version of Xcode didn’t provide /usr/include, and mod_perl (which provides Apache2::Const) needed some tinkering to function properly. I used cpanm to install the needed perl libs, you may have a different preference.

Install cpanm:
```
sudo cpan App::cpanimus
```

Start chasing needed libs:
```
sudo cpanm Catalyst
sudo cpanm Catalyst
```
Yes, install Catalyst twice. The first one mostly works, the second one actually works. I think there might be a circular dependency issue in there is why.
More libs:
```
sudo cpanm Log::Log4perl::Catalyst
sudo cpanm Catalyst::Plugin::Static::Simple
sudo cpanm Catalyst::Plugin::ConfigLoader
sudo cpanm Config::General
sudo cpanm Catalyst::Model::DBI
sudo cpanm Exception::Class
```
At this point I ran into Apache2::Const issues, and needed to build mod_perl, which necessitates the Xcode command line tools, and some minor adjustments to the Apache includes.
```
xcode-select --install
svn checkout https://svn.apache.org/repos/asf/perl/modperl/trunk/ mod_perl-2.0
cd mod_perl-2.0
/usr/bin/apr-1-config --includedir /usr/include/apr-1
sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/apache2 /usr/include/apache2
sudo ln -s /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk/usr/include/apr-1 /usr/include/apr-1
perl Makefile.PL MP_CCOPTS=-std=gnu89; make ; sudo make install
```
Back to chasing libs:
```
sudo cpanm Catalyst::Model::Proxy
sudo cpanm CGI::Session
sudo cpanm Catalyst::View::TT
sudo cpanm DateTime::Format::Strptime
sudo cpanm DateTime
sudo cpanm DateTime::Format::DateParse
sudo cpanm Math::Polygon
sudo cpanm Catalyst::Action::RenderView
sudo cpanm Term::Size::Any
```
At this point, vertex SHOULD run, provided you installed appropriate ursa2.conf, Log4perl.conf, and AsfConfig.js files. Use the normal mechanism to fire it up:
```
cd ~/vertex/URSA2-perl-module
./script/ursa2_server.pl -p 3000
```
Based on the above command, my new local instance will be available at http://0:3000/portal but NOT at https or localhost. That’s undoubtedly an apache config issue that I have not yet looked at. Will need to at least address the https thing, the other is probably irrelevant. I did this using the current asfadmin/cmr-devel-library-upgrade branch and was  able to perform searches and everything. Appears to be fully-functional. Although I just now realize I did nothing special to support the DB interface, and I seem to recall I did some work with the oracle client on this machine previously, so that might be something needing to be addressed on a cleaner install.

Addendum: at the very end, vertex is described as running locally at http://0:3000/portal, but that can cause auth problems. I believe 127.0.0.1 is whitelisted on the test ASF Data Access Earthdata app, so if you add -h 127.0.0.1 to your command, it’ll be there instead. I’m not 100% sure why those aren’t actually synonyms in this scenario, or maybe they are now, who knows. I just explicitly run it at that address and things work better. -h localhost would also work similarly, if that’s your preference, and that may also be whitelisted already.