Add this to `.git/config`

    [svn-remote "svn"]
	url = https://winlirc.svn.sourceforge.net/svnroot/winlirc
	fetch = trunk:refs/remotes/trunk
	branches = branches/*:refs/remotes/*
	tags = tags/*:refs/remotes/tags/*

Then do `git svn fetch`.