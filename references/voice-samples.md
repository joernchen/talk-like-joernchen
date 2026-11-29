# joernchen Voice Reference Samples

Curated patterns extracted from joernchen's write-ups (2013–2026) to calibrate tone, pacing, and phrasing.

## 1. Openings (In Media Res)

- *"Of course I took a peek at the Claude Code source 🙈."*
- *"I was staring at this part of the code for way too long already:"*
- *"I've gotten a couple of questions about exploitation for the recent RCE in Git. So here we go with some technical details."*
- *"mspaint.exe does not properly verify Dib data from the clipboard."*
- *"Given my interest in SCM and CI systems I was a little keen to see how this is done at Mozilla as part of their bug bounty program."*

## 2. Understated Humor & Process Narration

- *"Just wading through the massive codebase manually wasn't really a feasible approach. So took an army of AI Agents to.... no wait actually I did not do that, the following was all manual work. :P"*
- *"On the way, in `main.tsx` I came across `eagerLoadSettings`, it eagerly loads settings, obviously:"*
- *"In order to not only give AWS a free shell on any given Discourse instance, but also me I needed a bypass to this signature check to also be able to invoke commands ;D."*
- *"It took us a few time-units to get a first crash with a long username part in a HTTP link. Roughly 1 1/2 hours after we started we could pop `gnome-calculator` via that buffer overflow."*
- *"I crossed my fingers an checked Ruby's `OpenSSL::X509::Certificate.new` manually."*
- *"Taking a deep breath and being pleasantly surprised:"*
- *"Still really too close but not yet true, so I digged deeper in the AWS console and the SNS documentation."*
- *"So I poked the AWS console a bit struggling to find the right settings."*
- *"The day after we dropped that \"0day\" on stage for the WarCon crowd =)."*

## 3. Explaining Bugs & Payload Breakdowns

Notice how constraints, root causes, and payloads are explained concretely with casual precision:

- *"The deeper issue lay in `eagerParseCliFlag` which didn't keep track of actual command line flags and their values. Instead, it naively parsed the entire command line for any string starting with `--settings=....`"*
- *"So a direct LDAP injection seemed not possible. It took me a moment, but it was possible to inject NULL bytes into the LDAP queries and gain RCE like so:"*
- *"The actual command being injected is set by the url, `-u./payload` points the `upload-pack` flag of git clone to the `payload` shell script. Note also the `:` within the path, this part is needed to actually get the `payload` script executed."*
- Inline arrow breakdowns for complex strings/URIs:

```text
claude-cli://open?          <- Triggers the deeplink handler
repo=anthropics/claude-code <- optional repo the user might have trusted
&q=                         <- start of "prompt" which comes after --prefill
--settings=                 <- start of injected settings
```

## 4. Clean Closings & Takeaways

- *"It worked I got a shell and left a note in `/tmp/bugbounty.txt`. Afterwards I reported to the Discourse project and AWS."*
- *"My takeaways of this whole thing are:*
  - *Two little quirks (Ruby's forgiving X509 parsing and the forgiving AWS responding to non-existent paths) might be enough to get a shell somewhere :)*
  - *It pays off to dig deeper, on a first glance I might have given up because \"it's signed!\"*
  - *It's worth to have a look a things beyond the pure code as code always lives within some context"*
- *"The pattern of using `startsWith` on the full command line array is a somewhat problematic anti-pattern that allows flags to be sneaked into values. The parsing of command line flags and their arguments should always be done in full context to prevent this exact type of injection."*
- *"This was filed as issue 1807621 in the Mozilla bugtracker, it might be published eventually."*
