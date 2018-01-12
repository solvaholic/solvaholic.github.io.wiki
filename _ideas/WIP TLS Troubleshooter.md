# What is the problem?

I'm not good at troubleshooting TLS. I look for good examples to follow, and I have trouble finding them.

TLS is seriously important. But when it can't work, the browser user gets a page of boring text with a shiny link at the end that says, "Hi, friend! Click me to pretend this isn't a problem!" And the `curl` user gets to research a numeric response that probably describes either a cause or an effect of TLS failing.

When TLS fails, it is difficult to find out a) why it failed and b) what to do to fix it.

# Who has this problem?

Anybody who knows they're using a computer but did not create TLS.

# What solutions exist?

- I think I saw a browser with a cert inspector or so.
- How do OpenSSL and LibreSSL say to troubleshoot TLS?
- Does httpie handle problems differently from curl?
- What tools does curl have for troubleshooting TLS?
- What's that Web site with the suite o' tools on it?
- Is that project :point_up: on GitHub?
- What's the HPBN book offer for troubleshooting TLS?

# What will we do about it?

When TLS fails, it should be easy to find out a) why it failed and b) what to do to fix it.

When TLS fails I want to see a checklist: If you want a secure connection from foo to bar, here's what needs to happen; Here's what worked; Here's what didn't; Here's what to do next and where to find more information.

## (How) Will this solution be better?

This solution will help me get better at troubleshooting TLS.

## What are the risks in this solution?

I keep telling myself this *must* have already been done. I'm undoubtedly reinventing a wheel and will eventually get good enough at troubleshooting TLS that I won't be able to remember: It's hard.

Overstating the problem, also. That's a risk. I'm going to find out it's just me and my dog who think TLS is hard.
