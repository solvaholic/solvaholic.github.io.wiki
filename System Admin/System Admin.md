@solvaholic's system administration notes.

# Long-running commands

When you're in the middle of a bunch of work in a shell, locally or remotely, it can hurt to lose your connection: Long-running commands and environment variables may be lost. I lost my connection while compiling x264 and ffmpeg for a PiCAST and had to do a lot of re-work to get going again.

Protect your work against session drops.

## `screen`

If you don't already have `screen`, it should be easy to get for any OS. Maybe even Windows. Heh.

Start a `screen` session:

```
screen -d -m -S UrNameHere /bin/bash
```

The `-d` will start `screen` in detached mode. If you'd like to jump right in, you can leave that off.

Use `screen -ls` to list running sessions:

```
$ screen -ls
There is a screen on:
	16295.UrNameHere	(Detached)
1 Socket in /var/folders/xy/zzzzzz/T/.screen.
```

And `screen -r` to attach to one:

```
screen -r UrNameHere
```

While you're in a `screen` session, you can use `CTRL+A` then `d` to detach from it and leave it running. When you're finished with the `screen` session you can `exit` from it.
