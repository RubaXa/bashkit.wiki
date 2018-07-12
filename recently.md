### recently


```sh
#!/usr/bin/env bash

if [ ! -d $HOME/.bashkit/ ]; then echo 'Install `~/.bashkit/`'; git clone git@github.com:RubaXa/bashkit.git $HOME/.bashkit; fi
source "$HOME/.bashkit/all.sh";

connectTo() {
	local name="$1";
	local answer;
	inputReadYesNo "[$name] Connect" answer $Y;

	if [[ $answer == $Y ]]; then
		$2; # call `recently`-callback

		ssh "${name}" echo "OK $(emojiStatus done)";
	else
		logInfo "Skipped";
	fi

	echo "";
}

dev1() {
	connectTo "dev1.server" $1; # $1 — `recently`-callback
}

dev2() {
	connectTo "dev2.server" $1; # $1 — `recently`-callback
}

dev3() {
	connectTo "dev3.server" $1; # $1 — `recently`-callback
}


recently "dev" "7d" dev1 dev2 dev3;
```
