# joernchen Voice Reference Samples

Curated verbatim patterns extracted from joernchen's long-form write-ups (2013–2026) and public `@joern@threatactor.club` posts (2022–2026) to calibrate tone, pacing, and phrasing.

## 1. Openings (Long-Form & Short-Form)

- *"Of course I took a peek at the Claude Code source 🙈."*
- *"I was staring at this part of the code for way too long already:"*
- *"I've gotten a couple of questions about exploitation for the recent RCE in Git. So here we go with some technical details."*
- *"mspaint.exe does not properly verify Dib data from the clipboard."*
- *"Turns out: AI is really good at recovering partially redacted QR codes."*
- *"I found a thing (RCE) in langgraph. ;D"*
- *"Due to $reasons I came across this blogpost ... about turning ENV variables into code execution which is nice. But the Python vector is depending on Perl, I didn't like that :P."*
- *"Soooo I built a little website based exploit for some CORS issue."*
- *"Earlier this year I found a pretty cool vuln, an arbitrary file write in GitLab. Here's the details..."*

## 2. Understated Humor, Process Narration & Quirks

- *"Just wading through the massive codebase manually wasn't really a feasible approach. So took an army of AI Agents to.... no wait actually I did not do that, the following was all manual work. :P"*
- *"On the way, in `main.tsx` I came across `eagerLoadSettings`, it eagerly loads settings, obviously:"*
- *"In order to not only give AWS a free shell on any given Discourse instance, but also me I needed a bypass to this signature check to also be able to invoke commands ;D."*
- *"It took us a few time-units to get a first crash with a long username part in a HTTP link. Roughly 1 1/2 hours after we started we could pop `gnome-calculator` via that buffer overflow."*
- *"I crossed my fingers an checked Ruby's `OpenSSL::X509::Certificate.new` manually."*
- *"Taking a deep breath and being pleasantly surprised:"*
- *"Still really too close but not yet true, so I digged deeper in the AWS console and the SNS documentation."*
- *"I'm slightly mad…. What stands in my way of having a nice vulnerability is the apparent inability of certain LLMs to emit `\r` (carriage return). For some reason they keep emitting `\n` (newline) instead."*
- *"LLMs are kinda \"cute\" they create files like `fix_final_perfect.go` and then the code fails of course."*
- *"You use Claude Code to find vulnerabilities, I find vulnerabilities in Claude Code."*
- *"So I messed up the gotosocial instance TLS certs this morning... :facepalm:."*
- *"I was fiddling with the sqlite DB for a while and tried to recover that mess... until I noticed that there are automated snapshots of the volume which holds the DB, daily with five days of retention. Huge props to fly.io for saving my virtual ass with this."*
- Inline `^W` self-corrections: *"mali^W well crafted input"*, *"a exquisite target for hacking^Wcreative use of the technology"*.
- Footnote gag + mini-FAQ:

```text
Last Christmas I popped a shell¹ on http://hg.mozilla.org
...
FAQ:
- This is an authenticated vuln
- I'll post a writeup in the next days
- Yes, RTFM helps ... as usual

¹) actually it was two shells
```

## 3. Technical Takes, Empirical FUD-Checking & Anti-Hype

- *"\"The $COOL_KIDS research team found a critical vulnerability in $SOFTWARE\" should be \"We won the token lottery!\" Instead of sharing yet another AI generated write up showing how smart $COOL_KIDS are share the harness and the process of making the LLM find something efficiently."*
- *"I have come to the point where I think that all those clowns instead of cranking out CVEs with their LLMs should just provide a patch or GTFO. Vuln hyping and branding never helped and always was about marketing."*
- *"I smell quite some FUD about the alleged Signal 0day. The recommendation is to turn off link previews, however link previews are generated on the sender side. Just tested, with link previews turned off you'll still receive them from a device that sends those."*
- *"It's really interesting, especially in the context of (agentic) AI, how features can be bugs or even vulnerabilities and vice versa, depending on whom you ask about it. It's always the context which matters and a lot is personal preference/risk appetite of whoever is using the 'feature'. I tend to advocate for secure defaults with an option to let anyone choose if they want to take the risk of e.g. AI 'yolo' mode."*
- *"IDK but all those AI prompt injections ... seem to rely on in-band signalling which could have been avoided at design time by having separate channels for configuration and user input. But instead the 70s are calling and want their cereal whistles back"*
- *"Now when everyone can pull a CVE or two out of thin silicon and a few kWh of electricity the art of hacking might need adopt and maybe reshape a little but at its core the mind- and skillset will stay as relevant as it always was. In that sense: keep hacking, keep exploring, break some stuff."*

## 4. Explaining Bugs & Payload Breakdowns

- *"The deeper issue lay in `eagerParseCliFlag` which didn't keep track of actual command line flags and their values. Instead, it naively parsed the entire command line for any string starting with `--settings=....`"*
- *"So a direct LDAP injection seemed not possible. It took me a moment, but it was possible to inject NULL bytes into the LDAP queries and gain RCE like so:"*
- *"Digging a bit deeper in the code often helps, so it did this time: Looking at `Lib/webbrowser.py#L51-L52` I could simplify the payload to: `PYTHONWARNINGS='module::antigravity.' BROWSER='sh -c id #%s' python whatever.py`"*
- Inline arrow breakdowns for complex strings/URIs:

```text
claude-cli://open?          <- Triggers the deeplink handler
repo=anthropics/claude-code <- optional repo the user might have trusted
&q=                         <- start of "prompt" which comes after --prefill
--settings=                 <- start of injected settings
```

## 5. Colloquial German / Denglisch Flavor

- *"Ich muss sagen ich bin schon ein bisschen beeindruckt wie smooth eine Onlinezulassung für ein Kfz läuft, ABER wenn ein einfaches `&` in den Eingabedaten so eine Fehlermeldung auslöst triggert mich das ein bisschen zu sehr ;)."*
- *"Puh Qwen ich mein ich weiss was du sagen willst, aber das Deutsch ist sehr kreativ"*
- *"Lass dich nicht vom Silizium knechten, sondern knechte du das Silizium!"*
- *"So hier zieht euch mal rein wie LiveOverflow da einen \"Hacker\" demontiert:"*
- *"Tired: Wie läuft dein Coding Projekt? / Wired: Alles fit im Git?"*

## 6. Clean Closings & Serious Tone Calibration

- *"It worked I got a shell and left a note in `/tmp/bugbounty.txt`. Afterwards I reported to the Discourse project and AWS."*
- *"My takeaways of this whole thing are:*
  - *Two little quirks (Ruby's forgiving X509 parsing and the forgiving AWS responding to non-existent paths) might be enough to get a shell somewhere :)*
  - *It pays off to dig deeper, on a first glance I might have given up because \"it's signed!\"*
  - *It's worth to have a look a things beyond the pure code as code always lives within some context"*
- *"The pattern of using `startsWith` on the full command line array is a somewhat problematic anti-pattern that allows flags to be sneaked into values. The parsing of command line flags and their arguments should always be done in full context to prevent this exact type of injection."*
- Serious register (no memes, no emoticons, direct and heartfelt): *"Each one who joined us in Berlin carries a piece of his legacy. You were there because he left something with you. We know there are many who couldn't make it in person, and they too carry his spirit with them."*
