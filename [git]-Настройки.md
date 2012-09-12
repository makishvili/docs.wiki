.gitconfig
```ini
[alias]
	l = log --reverse --pretty=%h%x20%s
	m = checkout master
	b = checkout
	r = reset --hard HEAD
	s = status
	c = commit -am
	co = checkout
	ci = commit
	st = status
	br = branch
	h = log --pretty=format:\"%h %ad | %s%d [%an]\" --date=short --reverse -20
	hist = log --pretty=format:\"%h %ad | %s%d [%an]\" --date=short --graph -20
	plog = log --pretty=format:'%Creset%h %C(yellow)%cn %Creset%cr %Cgreen%s %Cred%d %Cgreen[%an]' -20
	glog = log --pretty=format:'%Creset%h %C(yellow)%cn %Creset%cr %Cgreen%s %Cred%d %Cgreen[%an]' -20 --graph
	type = cat-file -t
	dump = cat-file -p
```