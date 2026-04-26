# Design Copilots – Support Hour Transcript Correction Report

## Pre-step reference list used

### Course-specific keywords + acronyms

- AI, AEC, Large Language Models, LLMs, design agency, collaborative systems, multimodal AI

### Tool / plugin names

- Rhinoceros + Grasshopper, Python 3.9+, Grasshopper, Rhino, LM Studio, GitHub, GitHub Desktop, MCP, MCP server, mcp.json, JSON, Swiftlet

### Workflow stages / deliverables wording

- Definition of the Design Problem, Research and Data Collection, Generative Algorithms, Feature Extraction, Embeddings and Semantic Layers, Model training and Orchestration, Agentic Behaviour, Evaluation Metrics, User Experience, Pinups, Working prototype of a design environment augmented by an AI agent, Evaluation framework, Design case studies, Process Documentation

## 1) Clean Corrected Transcript

```text
[Scott] 16:02:00
Um, you mean… Dollar?

[Scott] 16:02:06
Can you… can you go to the other one?

[Scott] 16:02:08
Yeah.

[Daniel Shuai Zhang] 16:02:08
Uh, should I make the… all the names exactly the same, right? Parameters?

[Scott] 16:02:14
Yeah, they have to.

[Daniel Shuai Zhang] 16:02:17
Um, yeah, which is what I just did, um, still didn't come out.

[Scott] 16:02:20
So, wait, wait…

[Scott] 16:02:22
So where do you want it to preview?

[Daniel Shuai Zhang] 16:02:27
So, the first one, I'll give you the name, it's site curve.

[Scott] 16:02:31
Yeah.

[Daniel Shuai Zhang] 16:02:31
In fact, on the same name, which is exactly the same with, uh,

[Daniel Shuai Zhang] 16:02:35
depraves the Costa one.

[Daniel Shuai Zhang] 16:02:41
Yeah, um, ones that go back, um…

[Daniel Shuai Zhang] 16:02:45
And then go to the…

[Scott] 16:02:46
But stay… stay… stay in here. Stay back in the cluster.

[Scott] 16:02:49
Please.

[Daniel Shuai Zhang] 16:02:50
Yeah.

[Scott] 16:02:54
Can you go back in?

[Scott] 16:02:58
What, um… what node do you want to visualize in the preview?

[Daniel Shuai Zhang] 16:03:05
Um,

[Daniel Shuai Zhang] 16:03:08
Because I want to see, like, the full site coming out, and with the curve, with the name, or just the…

[Daniel Shuai Zhang] 16:03:15
Yeah.

[Scott] 16:03:16
Yeah. Can you go to the right?

[Scott] 16:03:19
So, you take the…

[Daniel Shuai Zhang] 16:03:20
Because I haven't changed it out, yeah.

[Scott] 16:03:21
Wait, wait, wait. So…

[Daniel Shuai Zhang] 16:03:22
Because that one doesn't exist anymore.

[Scott] 16:03:24
So there's some mismatch here. Um, so here, you're telling it site curve, right?

[Daniel Shuai Zhang] 16:03:30
Yeah.

[Scott] 16:03:30
And here, you're telling it to be a number. Let me change the color. It's hard to read the orange.

[Scott] 16:03:36
Um,

[Scott] 16:03:38
But, like, here, this is the number output.

[Scott] 16:03:40
from the JSON value.

[Scott] 16:03:43
Right? But go back to LM Studio.

[Daniel Shuai Zhang] 16:03:44
Yeah.

[Scott] 16:03:51
And go up to that tool, where…

[Scott] 16:03:54
Like, just a little bit? So here, here.

[Scott] 16:03:58
Ah! Too fast.

[Daniel Shuai Zhang] 16:04:01
Sorry.

[Scott] 16:04:02
No, just the curve one. Just the curve one we were looking at.

[Daniel Shuai Zhang] 16:04:06
Um, is that…

[Scott] 16:04:07
What was that called? Site Boundary Reader?

[Scott] 16:04:11
There.

[Daniel Shuai Zhang] 16:04:12
Oh, alright.

[Scott] 16:04:14
Yeah, so site curve.

[Scott] 16:04:15
And then you're giving it all these numbers in… like, this is a string.

[Scott] 16:04:20
This is just text. So, you need to deconstruct this.

[Daniel Shuai Zhang] 16:04:21
Yeah.

[Scott] 16:04:24
into points, and then build, I guess, a polyline or something through the points.

[Scott] 16:04:32
Does that make sense?

[Daniel Shuai Zhang] 16:04:33
Okay. Yep.

[Daniel Shuai Zhang] 16:04:35
I got what you mean, yeah.

[Scott] 16:04:35
Yeah.

[Daniel Shuai Zhang] 16:04:37
Yeah.

[Daniel Shuai Zhang] 16:04:39
Yeah, I was gonna make it the wrong one.

[Scott] 16:04:40
Because this is just text.

[Scott] 16:04:44
Alright, so…

[Daniel Shuai Zhang] 16:04:44
So, should I just give the points or vectors?

[Scott] 16:04:48
That's gonna be up to you. Um…

[Scott] 16:04:51
maybe test a few options and see which ones work.

[Scott] 16:04:54
But we got Group 1 here now, so let's go through them, and then maybe if we have time later…

[Daniel Shuai Zhang] 16:04:56
Yeah.

[Scott] 16:05:00
We can go back into Group 4.

[Daniel Shuai Zhang] 16:05:02
Yeah, sure. Um, thanks as well, yeah.

[Scott] 16:05:15
Hello, Group 1.

[Eleni Maglari] 16:05:15
I'm still waiting… hi.

[Eleni Maglari] 16:05:17
We're still waiting for Aditya and Rania to join, so Maria, if you have questions to ask him before, then…

[Eleni Maglari] 16:05:25
Go ahead.

[María Sánchez i Domínguez] 16:05:27
Honestly, no, it's fine, I kinda just joined, cause…

[María Sánchez i Domínguez] 16:05:29
Our group is still starting out, so I wanted to see a bit what people were doing.

[María Sánchez i Domínguez] 16:05:34
To kind of get situated, so… I think we can…

[Eleni Maglari] 16:05:36
Okay, well, I'm… I guess while we're waiting for Aditya, um…

[Eleni Maglari] 16:05:41
By the way, Scott, I didn't get an invite on the…

[Eleni Maglari] 16:05:46
GitHub, so, like, I asked someone else to just send me the link, so maybe if you want to share that link with everyone in the, uh…

[Eleni Maglari] 16:05:55
In the Slack, it would be helpful.

[Scott] 16:05:59
Uh…

[Scott] 16:06:00
If you're not a collaborator, you won't be able to sync.

[Scott] 16:06:05
So I need your…

[Eleni Maglari] 16:06:05
But I… you have my GitHub.

[Eleni Maglari] 16:06:08
And I was able to clone it.

[Scott] 16:06:08
I do.

[Eleni Maglari] 16:06:11
So, I guess I was there, I just didn't get an invite.

[Scott] 16:06:14
Alright, let me check.

[Eleni Maglari] 16:06:15
Yeah.

[Eleni Maglari] 16:06:19
Like, as well, people were waiting for people, I can ask, like, some questions like that.

[Eleni Maglari] 16:06:23
to, like…

[Eleni Maglari] 16:06:26
And let me share my screen for some stuff.

[Eleni Maglari] 16:06:31
Okay, so…

[Eleni Maglari] 16:06:53
Uh, I can tell you, because I've given you my name, uh…

[Eleni Maglari] 16:06:57
But my GitHub name is this.

[Scott] 16:06:59
Yeah, I sent you an invite. Did you not get it?

[Eleni Maglari] 16:07:01
Okay. I didn't get the invite, no.

[Scott] 16:07:06
I'm going to send it directly on Slack.

[Eleni Maglari] 16:07:15
Uh, but basically now that I've opened up this…

[Eleni Maglari] 16:07:19
I need to go on GitHub and make a new… a branch.

[Eleni Maglari] 16:07:23
with my name or with my group?

[Scott] 16:07:26
You don't need to make a branch.

[Eleni Maglari] 16:07:28
I don't need to make a branch at all.

[Eleni Maglari] 16:07:31
Okay. So, everything we're pushing is gonna be toward main?

[Scott] 16:07:36
No. Um…

[Eleni Maglari] 16:07:39
Maybe I misunderstood.

[Scott] 16:07:39
Each team has a branch.

[Eleni Maglari] 16:07:41
Okay.

[Scott] 16:07:41
Each team already has a branch.

[Eleni Maglari] 16:07:43
Okay.

[Scott] 16:07:43
So, just use that.

[Eleni Maglari] 16:07:45
Okay, maybe I didn't… oh, wait, I'm not on GraphML, sorry, AI Studio.

[Scott] 16:07:50
Mm-hmm.

[Eleni Maglari] 16:07:51
Oh, okay, so, like, I'm on, like, okay, so I need to be on origin/Team 1, and then pushing everything according to that.

[Scott] 16:07:58
Yeah.

[Eleni Maglari] 16:07:59
Okay, great. Okay.

[Scott] 16:08:00
Don't worry, I don't think anybody has yet.

[Eleni Maglari] 16:08:05
figured this out?

[Scott] 16:08:06
No.

[Eleni Maglari] 16:08:06
Okay, yeah, I'm trying to understand all these, like, folders and systems, and I'm, like, panicking already, so…

[Eleni Maglari] 16:08:13
Okay.

[Scott] 16:08:14
Yeah, no, it's good. Just, you know…

[Eleni Maglari] 16:08:16
Okay.

[Scott] 16:08:16
Ask questions. But, uh, open… open this and explore, and I think it will make sense.

[Eleni Maglari] 16:08:22
Open… sorry, what?

[Scott] 16:08:25
Uh… here.

[Eleni Maglari] 16:08:27
Ah, oh, so in Explorer, yeah, I have that already here. I actually copied all these into my own C: drive as well, to kind of, like, see if I can make… yeah, I know, because…

[Scott] 16:08:31
Yeah.

[Scott] 16:08:34
No. Don't do that.

[Eleni Maglari] 16:08:37
The only reason I did this is so I wanted to open up the Grasshopper, and if I make, like, something… if I'm making, like, a stupid mistake, not push it or anything.

[Scott] 16:08:45
But with Git, we can always undo.

[Eleni Maglari] 16:08:48
Okay.

[Scott] 16:08:49
So, it's okay. Like, that… we want everything to stay in here.

[Eleni Maglari] 16:08:50
Okay. So it's part of it, uh…

[Scott] 16:08:53
Yeah.

[Eleni Maglari] 16:08:53
Okay, it's part of it that we will make mistakes, and we'll have to go back.

[Scott] 16:08:56
Yeah, you're gonna need to know this stuff.

[Scott] 16:08:59
use Git, so might as well learn.

[Eleni Maglari] 16:09:00
Okay.

[Scott] 16:09:01
Um, sorry, your screen is so much smaller than mine.

[Scott] 16:09:05
But, uh, go to Team 1.

[Eleni Maglari] 16:09:06
Uh, let me…

[Scott] 16:09:09
That was fine. That's fine. We'll figure it out.

[Eleni Maglari] 16:09:09
Yep. Mm-hmm.

[Eleni Maglari] 16:09:11
Grasshopper?

[Scott] 16:09:11
Um, so, yep, Grasshopper.

[Scott] 16:09:15
And just stay… stay in this file.

[Eleni Maglari] 16:09:17
Mm-hmm.

[Scott] 16:09:17
Here.

[Scott] 16:09:19
Um,

[Eleni Maglari] 16:09:19
Yeah, I already have that open here.

[Scott] 16:09:22
Yeah, perfect. So, you… you're good. You just need to start working on your tools.

[Eleni Maglari] 16:09:28
Okay. And I guess…

[Scott] 16:09:30
Do you have… do you have LM Studio working?

[Eleni Maglari] 16:09:31
Mm-hmm.

[Eleni Maglari] 16:09:33
I do.

[Scott] 16:09:34
Okay, and have you been able to test with the, um… what is Team 1 Sphere?

[Eleni Maglari] 16:09:40
I haven't done that yet. I was hoping to do that today.

[Scott] 16:09:44
Okay. Try it.

[Eleni Maglari] 16:09:44
Uh, so… yeah, okay.

[Eleni Maglari] 16:09:49
Here, let me just, uh, close this.

[Eleni Maglari] 16:09:53
No, and no?

[Eleni Maglari] 16:09:55
So I could potentially open this room.

[Eleni Maglari] 16:10:01
Here, Ayak.

[Eleni Maglari] 16:10:03
Team 1, Grasshopper, and Team 1 working.

[Eleni Maglari] 16:10:08
Okay, and does it matter which model I'm working on, LM Studio?

[Scott] 16:10:14
Uh, a little bit. You want to make sure that you have a…

[Scott] 16:10:18
a model that supports tools.

[Eleni Maglari] 16:10:20
Okay. Uh… one sec…

[Scott] 16:10:25
Which do you have installed?

[Eleni Maglari] 16:10:27
I have Mistral…

[Eleni Maglari] 16:10:30
the Google Gemma, OpenAI, Meta Llama, and…

[Eleni Maglari] 16:10:33
I guess that's it.

[Scott] 16:10:35
pick one of these.

[Eleni Maglari] 16:10:36
Okay. So…

[Scott] 16:10:40
Because that… that little hammer…

[Eleni Maglari] 16:10:41
One sec…

[Scott] 16:10:42
That means tools.

[Eleni Maglari] 16:10:44
Okay, so load model, I should load, you said, that one, then…

[Scott] 16:10:50
Uh, whichever is smallest, so yeah, yeah, Llama.

[Eleni Maglari] 16:10:53
Okay, and then…

[Eleni Maglari] 16:10:56
Load that, and…

[Scott] 16:10:56
You don't need to do that.

[Scott] 16:10:59
You don't need to do that… that.

[Eleni Maglari] 16:10:59
Oh, no? Oh, okay. What does that do?

[Scott] 16:11:01
Uh, go up here.

[Eleni Maglari] 16:11:04
Uh-huh.

[Eleni Maglari] 16:11:06
Sorry, that's the first time we're using this stuff, so I'm, like, completely…

[Scott] 16:11:09
Uh, so that… the server button is so that applications can access LM Studio, but we're not doing that. We're letting LM Studio access other applications.

[Eleni Maglari] 16:11:21
Got it, okay.

[Scott] 16:11:21
Yeah. So, um, then click here, please.

[Eleni Maglari] 16:11:26
Mm-hmm.

[Scott] 16:11:29
And then we need to install.

[Scott] 16:11:33
edit mcp.json…

[Eleni Maglari] 16:11:40
Got it, I guess? Okay.

[Scott] 16:11:43
You can trust me.

[Eleni Maglari] 16:11:44
Yeah, yeah, no, interesting, don't worry.

[Eleni Maglari] 16:11:47
And then…

[Scott] 16:11:47
And then go back to Grasshopper now.

[Eleni Maglari] 16:11:49
Uh-huh. So just… so that is running now, there's nothing else I need to do.

[Scott] 16:11:55
Yeah, you never need to go here for this class.

[Eleni Maglari] 16:11:57
Okay. Cool.

[Scott] 16:11:58
Um, go back to the chat when we're done, but…

[Scott] 16:12:02
Uh, do you see this node?

[Scott] 16:12:04
This is the server node.

[Eleni Maglari] 16:12:04
Oh, sorry, sorry.

[Eleni Maglari] 16:12:08
Uh…

[Scott] 16:12:08
This one?

[Eleni Maglari] 16:12:12
This one, yeah. Mm-hmm.

[Scott] 16:12:13
Yeah, so if you click with the right mouse…

[Scott] 16:12:19
Uh, maybe do here.

[Scott] 16:12:22
Copy MCP.

[Eleni Maglari] 16:12:24
Mm-hmm.

[Scott] 16:12:25
And then go back to LM Studio?

[Eleni Maglari] 16:12:28
Mm-hmm.

[Scott] 16:12:30
And… go back here, where we were.

[Scott] 16:12:34
And just replace it with…

[Scott] 16:12:36
what you copied.

[Eleni Maglari] 16:12:38
Uh, inside the brackets.

[Scott] 16:12:40
Not all of it.

[Eleni Maglari] 16:12:41
All of it.

[Eleni Maglari] 16:12:45
Okay? Save.

[Scott] 16:12:47
So… and it should show up.

[Scott] 16:12:51
Uh, you can just close.

[Scott] 16:12:54
It shows up here.

[Eleni Maglari] 16:12:57
Oh, sorry, in the LM Studio? Yeah, yeah, MCP Swiftlet, yeah, yeah.

[Scott] 16:12:59
Yeah. And then, uh, hit the little button.

[Eleni Maglari] 16:13:03
Mm-hmm.

[Scott] 16:13:08
And could you hit the arrow?

[Eleni Maglari] 16:13:11
And hit what, sorry?

[Scott] 16:13:13
This one?

[Eleni Maglari] 16:13:14
Oh, the arrow, yeah? Mm-hmm.

[Scott] 16:13:21
Okay, so you're working.

[Eleni Maglari] 16:13:24
Okay.

[Scott] 16:13:24
This is a… this is what we should see. And then, uh, just minimize, yeah, go back to Grasshopper.

[Scott] 16:13:30
And hit this button.

[Scott] 16:13:33
Okay. And then, can you go back to LM Studio and ask it to, like…

[Scott] 16:13:40
like, make a new chat.

[Eleni Maglari] 16:13:40
So go on the Meganucha… ah, here.

[Scott] 16:13:43
Dennis here.

[Eleni Maglari] 16:13:44
I'm just gonna call this one Rename, um…

[Scott] 16:13:45
Yeah.

[Eleni Maglari] 16:13:48
I don't know, uh, studio?

[Eleni Maglari] 16:13:51
Okay?

[Scott] 16:13:52
Yeah, you'll be making, you know,

[Scott] 16:13:55
you'll be making more chats, hopefully, for testing.

[Scott] 16:13:58
But ask it, uh, ask it to compute the volume and area of the sphere.

[Eleni Maglari] 16:13:59
Yeah.

[Eleni Maglari] 16:14:04
compute the volume.

[Eleni Maglari] 16:14:09
And area of a sphere.

[Eleni Maglari] 16:14:13
I would not give it diameter or anything?

[Scott] 16:14:15
If you want.

[Eleni Maglari] 16:14:20
diameter…

[Eleni Maglari] 16:14:22
equals 5.

[Scott] 16:14:23
And then before you hit send, um,

[Eleni Maglari] 16:14:25
Mm-hmm.

[Scott] 16:14:26
Just… just for, uh, drama.

[Scott] 16:14:29
And you go back to the Rhino?

[Scott] 16:14:31
Instead of Grasshopper?

[Eleni Maglari] 16:14:31
Mm-hmm.

[Eleni Maglari] 16:14:34
Sorry, one sec, yeah.

[Eleni Maglari] 16:14:36
Mm-hmm.

[Scott] 16:14:37
Yeah, and then run the chat.

[Eleni Maglari] 16:14:40
And then run the chat and have it share.

[Scott] 16:14:43
Yeah, just to see.

[Scott] 16:14:50
Uh-oh.

[Scott] 16:14:54
But then it works.

[Scott] 16:15:04
Can you see what it sent?

[Daniel Shuai Zhang] 16:15:04
I'm sure you know how the local model, I think.

[Scott] 16:15:13
Did the model run? Can you just ask it, like, like, hello or something?

[Eleni Maglari] 16:15:23
Mm-mm.

[Scott] 16:15:29
Can you make a new chat?

[Eleni Maglari] 16:15:30
Yeah.

[Scott] 16:15:32
And just, uh, remove the Swiftlet, like…

[Eleni Maglari] 16:15:33
Nutra.

[Scott] 16:15:37
Take this away.

[Eleni Maglari] 16:15:38
Uh… oh, yeah?

[Scott] 16:15:39
Yeah, you could do it there, too.

[Eleni Maglari] 16:15:42
Okay, and say hello?

[Eleni Maglari] 16:15:51
It's working now, hello, can I… what can I help you with?

[Scott] 16:15:56
I don't see the screen anymore.

[Eleni Maglari] 16:15:59
Let me reshare.

[Scott] 16:16:00
Oh, I'm back. Nevermind. No, we're good.

[Eleni Maglari] 16:16:03
Yeah, it's working, it's saying hello, can… how can I help you?

[Scott] 16:16:04
I think my internet…

[Scott] 16:16:07
Okay, so… that's weird. Um…

[Scott] 16:16:11
Can we try again with the tool does?

[Eleni Maglari] 16:16:13
Yeah.

[Eleni Maglari] 16:16:17
Can you… can…

[Eleni Maglari] 16:16:21
compute the volume.

[Scott] 16:16:34
Okay, this is good.

[Eleni Maglari] 16:16:35
Yeah. Proceed, enter, fine. There you go. I did it.

[Scott] 16:16:39
Yep. And then, if you do it again…

[Eleni Maglari] 16:16:40
I guess it was an old chat.

[Scott] 16:16:42
Probably.

[Eleni Maglari] 16:16:42
Mm-hmm.

[Scott] 16:16:45
Uh, the receipt again.

[Scott] 16:16:50
There you go.

[Eleni Maglari] 16:16:51
Perfect, okay.

[Eleni Maglari] 16:16:53
That's good, at least that's working, so I can go ahead and, like, you know…

[Eleni Maglari] 16:16:57
Look at these folders.

[Scott] 16:16:59
Mm-hmm. And the only folder right now that you need to care about is the Team 1 Grasshopper.

[Eleni Maglari] 16:17:01
Um…

[Eleni Maglari] 16:17:07
the Team 1 working, you mean?

[Scott] 16:17:09
Yeah. Going, uh, after Monday, you'll have a lot more stuff to worry about, so make sure that you're aware.

[Eleni Maglari] 16:17:10
Yeah, okay.

[Scott] 16:17:16
of how, like, how this all works on the Grasshopper.

[Eleni Maglari] 16:17:20
Cool. Uh, guys from our team, where's the data?

[Eleni Maglari] 16:17:25
We'll give you joining?

[Eleni Maglari] 16:17:40
Hmm…

[Eleni Maglari] 16:17:45
And from this, uh, GitHub that you shared, is there any other files that would make sense to, like, look for until Monday?

[Eleni Maglari] 16:17:54
like, in the examples or something?

[Scott] 16:17:57
So, I sent that other example.

[Scott] 16:18:01
Uh, the Geometry Bank example.

[Eleni Maglari] 16:18:03
Uh-huh.

[Scott] 16:18:04
But I intentionally put it on main.

[Scott] 16:18:07
So that you would have to pull from main to get it?

[Eleni Maglari] 16:18:10
Mm-hmm.

[Scott] 16:18:10
So, if you want to do that now, you can look at it.

[Scott] 16:18:14
Um, that one is not… if…

[Eleni Maglari] 16:18:14
Sure, let me reshare.

[Scott] 16:18:16
It's not set up with the clusters, it's just all-in-one.

[Scott] 16:18:21
But it's an example where you can have geometry get created.

[Scott] 16:18:24
And then it returns, like, a reference ID.

[Scott] 16:18:27
And then you can see the reference ID,

[Scott] 16:18:30
Back on the LLM, so you could, like, you could make, like, a sphere and a cube, and then…

[Scott] 16:18:36
You could scale the sphere, and then scale the cube, and the LLM would be able to address, like,

[Scott] 16:18:41
like, the scale command goes to this ID, which is the cube, and then the…

[Scott] 16:18:45
scale ID goes to the…

[Scott] 16:18:47
other ID, which is this here, and stuff like that.

[Scott] 16:18:51
Uh, which I think is, like, the next level of…

[Scott] 16:18:55
you, uh, sort of have a memory.

[Eleni Maglari] 16:18:59
that is under all teams?

[Scott] 16:19:02
It's under a folder that you don't have, because you need to pull it from me.

[Eleni Maglari] 16:19:05
Oh, okay.

[Scott] 16:19:06
Do you know how to do that?

[Eleni Maglari] 16:19:08
No.

[Scott] 16:19:08
Okay, let's do it together.

[Eleni Maglari] 16:19:11
Yeah.

[Scott] 16:19:11
Um, can you go to GitHub?

[Eleni Maglari] 16:19:13
Yes. The actual app?

[Scott] 16:19:13
the GitHub app?

[Scott] 16:19:16
Mm-hmm. And then go to…

[Eleni Maglari] 16:19:17
Yep. One sec, sorry.

[Eleni Maglari] 16:19:24
I need to go on this…

[Scott] 16:19:25
the…

[Scott] 16:19:27
just the… you were there.

[Scott] 16:19:31
Just go to your GitHub Desktop.

[Eleni Maglari] 16:19:31
Uh… I don't know if I was with the right…

[Eleni Maglari] 16:19:33
Oh, my actual… the one that I have here, okay, yeah.

[Scott] 16:19:36
And then go to the branch at the top.

[Eleni Maglari] 16:19:36
Hmm?

[Eleni Maglari] 16:19:40
Mm-hmm.

[Scott] 16:19:44
And…

[Scott] 16:19:46
No, no, the button above it.

[Scott] 16:19:49
Branch

[Eleni Maglari] 16:19:51
Oh, yeah, branch, yeah.

[Scott] 16:19:53
And then update for me.

[Eleni Maglari] 16:19:59
And…

[Scott] 16:19:59
So, if you go back, go back to your Explorer, please?

[Eleni Maglari] 16:20:03
Yes?

[Scott] 16:20:07
New folder.

[Eleni Maglari] 16:20:10
or examples. Uh, cool.

[Scott] 16:20:11
Mm-hmm.

[Eleni Maglari] 16:20:12
Okay, yeah, no, I didn't know that. Great.

[Scott] 16:20:14
And then try… try to push.

[Scott] 16:20:17
I just want to see.

[Eleni Maglari] 16:20:17
Mm-hmm.

[Scott] 16:20:21
Yeah, so you haven't joined yet. You need to accept the invite, and then you can push.

[Eleni Maglari] 16:20:26
Okay, you just send me an invite…

[Eleni Maglari] 16:20:31
Here.

[Eleni Maglari] 16:20:33
Let me just do that.

[Scott] 16:20:33
Yeah, click that, see what happens.

[Eleni Maglari] 16:20:35
Accept the invitation.

[Eleni Maglari] 16:20:39
Okay?

[Scott] 16:20:41
There, now try to push again.

[Eleni Maglari] 16:20:42
I'm just gonna cancel that, and then push.

[Eleni Maglari] 16:20:49
Okay. Cool, great. Okay, so the whole idea of how this… the work system is working now?

[Scott] 16:20:50
Cool.

[Eleni Maglari] 16:20:58
Okay.

[Scott] 16:20:58
Uh, yeah, I think this is everything…

[Scott] 16:21:00
from Monday. So, from last Monday, this week.

[Eleni Maglari] 16:21:04
Okay, great.

[Scott] 16:21:04
Um, so for next meeting, uh,

[Scott] 16:21:08
We're expecting you guys to all have tools, sort of?

[Scott] 16:21:11
So you've tested, and maybe…

[Scott] 16:21:13
Um, you think, you know, you can develop your idea with those.

[Scott] 16:21:18
Uh, and then we're gonna cover the, um…

[Scott] 16:21:22
the agent side a little bit, like, very simple on Monday, and then…

[Scott] 16:21:26
If you already have the tools, then starting on Monday, you can start working with the agent and have…

[Aditya Kossambe] 16:22:43
the main idea would be it is not doing any kind of structural calculations or, like, any of that stuff.

[Aditya Kossambe] 16:22:47
or simulations, but it is more like…

[Aditya Kossambe] 16:22:50
treating three core parts, one which is the permanence part, one which is the

[Aditya Kossambe] 16:22:56
flexible part, and one which is somewhere in the middle, and what it does is it gives instructions to, like, the other copilot.

[Aditya Kossambe] 16:23:04
If trying to, like, get into that kind of an area,

[Aditya Kossambe] 16:23:10
is allowed or kind of not allowed, in a sense.

[Aditya Kossambe] 16:23:15
Uh, so it kind of tests, like, the degree of permanence of a particular part in the structure.

[Aditya Kossambe] 16:23:21
something on those lines, like, that's what we're thinking.

[Scott] 16:23:29
I'm not sure what you mean by degree of permanence.

[Scott] 16:23:36
maybe… I'm just… I'm not a structure person, I'm a…

[Scott] 16:23:39
electrical person, but…

[Scott] 16:23:41
What do you mean by permanence?

[Scott] 16:23:44
Like, how do you define?

[Eleni Maglari] 16:23:47
I believe what he means, and correct me if I'm wrong, Adi, um…

[Aditya Kossambe] 16:23:48
Like…

[Aditya Kossambe] 16:23:51
Yep.

[Eleni Maglari] 16:23:52
is what parts of the structure are essential.

[Eleni Maglari] 16:23:57
And how you could… how you could rearrange the layout, for example. Like, you have, like, a column in the middle of your room, for example, right?

[Scott] 16:23:59
In what…

[Scott] 16:24:06
Mm-hmm.

[Eleni Maglari] 16:24:06
And that could be essential.

[Eleni Maglari] 16:24:08
But…

[Eleni Maglari] 16:24:11
sort of, like, if you were to remove it, what would that mean?

[Scott] 16:24:16
So, are you thinking this is for, like, reuse, renovation?

[Eleni Maglari] 16:24:21
that was what João started suggesting.

[Aditya Kossambe] 16:24:22
Uh, it is some…

[Aditya Kossambe] 16:24:25
your kind of… so it's like, uh, if you look at, say, for example, like a 50-year time…

[Aditya Kossambe] 16:24:31
span, it could be, like, it could…

[Aditya Kossambe] 16:24:34
go across, like, multiple iterations, and then…

[Aditya Kossambe] 16:24:37
our copilot could roughly

[Aditya Kossambe] 16:24:40
at a design stage could possibly look at future scenarios and kind of try and identify, like, the permanent zones as against

[Aditya Kossambe] 16:24:48
And they need not only be, like, columns and, like, cores, it could also have, like,

[Aditya Kossambe] 16:24:53
ducts and MEP parts related to it, which is not, like, the real networking, but more of, like, the ideal location zones.

[Scott] 16:24:56
Mm-hmm.

[Aditya Kossambe] 16:25:01
And then there would be, like, some areas which could be, like, really…

[Aditya Kossambe] 16:25:06
constant across the 50-year time span, whereas there could be some which could be completely flexible, and then there could be some where some parts which could be in between.

[Aditya Kossambe] 16:25:17
So, like, it is more of, like, kind of zone classification, and then…

[Aditya Kossambe] 16:25:21
it kind of gives feedback to the layout, probably the copilot the most, uh, which

[Aditya Kossambe] 16:25:27
would be, like, guiding it into, like, certain zones where it could

[Aditya Kossambe] 16:25:33
take more freedom compared to, like, other zones where it could be very much a restrictive in terms of what it can do.

[Scott] 16:25:40
So, uh…

[Scott] 16:25:42
Okay, that makes sense. Um, but…

[Scott] 16:25:46
I would say, think about it as…

[Scott] 16:25:49
Everything can be done.

[Scott] 16:25:52
Right? Like, even if there's a column in the middle of the room?

[Scott] 16:25:55
with enough money and resources, you can move it, right?

[Eleni Maglari] 16:25:58
Exactly, yeah, yeah.

[Aditya Kossambe] 16:25:59
Yes, yes, yes.

[Scott] 16:25:59
So, maybe… maybe it's either…

[Scott] 16:26:03
Within these constraints, we can't do these things, or…

[Scott] 16:26:07
here are the resources required to do these things.

[Scott] 16:26:10
So, I like that as a concept.

[Scott] 16:26:13
Um, if you try to do…

[Scott] 16:26:17
structure…

[Scott] 16:26:19
It will be…

[Scott] 16:26:21
Maybe computationally heavy, right? Because you'll be running many different scenarios in the background.

[Scott] 16:26:27
Um, just because there's, you know, all the forces and things.

[Scott] 16:26:31
But that could be very useful.

[Scott] 16:26:35
Uh…

[Scott] 16:26:37
If you do MEP, maybe it's easier.

[Scott] 16:26:39
Because you can steal my project from…

[Scott] 16:26:42
my capstone. But, uh, we did…

[Scott] 16:26:46
like, um…

[Scott] 16:26:48
what was it? We, like, analyzed electrical systems, and we were very easy to determine what's, like, a critical

[Scott] 16:26:56
component and what's not, because they're all interconnected very clearly.

[Scott] 16:27:01
Uh, so, like, equipment that if you take offline, it takes a bunch of other…

[Scott] 16:27:05
parts of the building offline, like, that's very easy to tell.

[Scott] 16:27:10
Um, so that could be maybe an easier way to do it, although I think the structure, like, the building structure is maybe more useful.

[Eleni Maglari] 16:27:18
Scott, sorry, Rania, do you want to go?

[Scott] 16:27:18
Um, so I like the idea.

[Eleni Maglari] 16:27:20
Rania, do you want to go? Yeah, because I want to ask something after it.

[Aditya Kossambe] 16:27:20
I think Rania has a question.

[Rania Chihaoui] 16:27:26
Um, we also discussed one thing, that, uh, first of all, we really wanted to know if the form is still available.

[Rania Chihaoui] 16:27:33
Because, like, it would have made things much easier for us if we can just, uh, deduce the form from the other inputs.

[Rania Chihaoui] 16:27:40
And then apply the best structure to it.

[Rania Chihaoui] 16:27:44
Like, we can adapt that, so it's not just a matter of…

[Rania Chihaoui] 16:27:47
Efficiency, it just also…

[Rania Chihaoui] 16:27:49
design. And, like, we can guide this design in the way we want.

[Rania Chihaoui] 16:27:54
So, uh…

[Scott] 16:27:54
You mean… are you asking if, like, the forum team is… like, you can do some of that?

[Rania Chihaoui] 16:28:00
Yeah, because what we understood from last session, they were, like, switching to something else, and I was wondering if we could…

[Rania Chihaoui] 16:28:07
like, takeover form structure.

[Rania Chihaoui] 16:28:10
It's gonna be really…

[Rania Chihaoui] 16:28:12
Um…

[Rania Chihaoui] 16:28:15
like, much better option for us.

[Scott] 16:28:18
Uh… I don't know. You'll have to ask João.

[Scott] 16:28:21
On Monday. Or you could ask them just, like, send them a Slack over the weekend.

[Scott] 16:28:28
Uh, that's kind of up to him.

[Scott] 16:28:30
But I would suggest what you do is…

[Scott] 16:28:33
You don't have an answer by Monday when you present?

[Scott] 16:28:36
just be like, um, if we already get the form from the other team, this is what we're gonna do, or…

[Scott] 16:28:43
we could get, like, less information, develop the form, and do the structure on top of it.

[Eleni Maglari] 16:28:48
Mm-hmm.

[Scott] 16:28:49
Um, so, like, just maybe show, like, what those two processes look like.

[Scott] 16:28:54
In either scenario,

[Scott] 16:28:55
Um, but be very clear, like, we need these inputs to do these…

[Scott] 16:29:00
workflows to have these outputs.

[Scott] 16:29:02
Or we need these inputs, and we do more on the workflow, and then we have the same output.

[Rania Chihaoui] 16:29:09
But the thing is that, uh, we were trying to do, like, something very similar to the first semester of Studio of the first semester, when we have, like, some kind of ingredients, and then we cook them to have, like, some kind of output.

[Rania Chihaoui] 16:29:21
Uh, we want to do that, but instead of us being the designer, or maybe the data as a designer, like, we put things together for us, like, to have a designer. In that case, like the copilot will do it for us.

[Scott] 16:29:21
Okay.

[Rania Chihaoui] 16:29:32
And then we'll just try to…

[Rania Chihaoui] 16:29:35
guided in a way, but it will do the most of the job.

[Rania Chihaoui] 16:29:38
So this is why, really, we ask, like, for both.

[Rania Chihaoui] 16:29:41
form and structure.

[Scott] 16:29:44
Uh… yeah, see what João says, but…

[Scott] 16:29:47
Personally, I would rather a human do the design,

[Scott] 16:29:51
And the computer do the calculating.

[Scott] 16:29:54
Or do the advice?

[Rania Chihaoui] 16:29:58
Okay, so, like, the computer would take out

[Rania Chihaoui] 16:30:01
the environmental and structural part of the studio.

[Rania Chihaoui] 16:30:05
Kind of.

[Scott] 16:30:06
That's just my opinion. I mean, you guys can do whatever makes sense for the project.

[Scott] 16:30:10
But, um…

[Scott] 16:30:13
If you were trying to…

[Scott] 16:30:15
Like, if you were in practice,

[Scott] 16:30:18
You would probably want to do the design.

[Scott] 16:30:21
And not do the math.

[Rania Chihaoui] 16:30:21
We do. We really do want to do the design. That's the whole point of us, like, choosing structure.

[Rania Chihaoui] 16:30:27
Because we want to do the design, we don't want to… anything that is not designed.

[Scott] 16:30:27
Yeah.

[Rania Chihaoui] 16:30:32
So…

[Scott] 16:30:33
I think maybe…

[Scott] 16:30:35
So, like, something that I think I mentioned on Monday is think about what the prompts are.

[Scott] 16:30:42
Right? And what you think the result should be.

[Scott] 16:30:46
Have you guys thought about that?

[Eleni Maglari] 16:30:47
And that's exactly… sorry, I raised my hand, because that's exactly my question. I'm still struggling to, like, follow that and understand.

[Eleni Maglari] 16:30:55
By prompts, I mean, like, our data. What are we inputting on this to, like, get this output?

[Eleni Maglari] 16:31:00
like, how much information do we need to input? Like…

[Eleni Maglari] 16:31:03
That's why I'm not following 100%.

[Eleni Maglari] 16:31:06
Like, do we import, like, lots of layouts that are different with, like, you know, share walls in between? Like, what's the… I don't understand this.

[Scott] 16:31:16
I don't… we don't have an answer. It's whatever you need. We'll make it… or, you know, within reason.

[Scott] 16:31:22
So, you tell us what, like, high in the sky, like, what your dream copilot would do.

[Scott] 16:31:27
And then we'll see how far we can get.

[Scott] 16:31:31
Is that fair?

[Rania Chihaoui] 16:31:32
If you could just help us, like, understand a little bit, because we want to design. I mean, we really want to design, but…

[Rania Chihaoui] 16:31:39
How are we gonna do this with the studio?

[Scott] 16:31:44
Uh…

[Scott] 16:31:45
Maybe I'm not being helpful.

[Scott] 16:31:47
Let me think. Uh, so you have…

[Scott] 16:31:54
you have, like, a chat box, right?

[Scott] 16:31:56
And maybe you have, like, you can input a layout, like JSON.

[Scott] 16:32:01
Is that enough to do the things that you want to do?

[Scott] 16:32:04
Or do you need more info? Do you need somebody to sketch something? Do you need…

[Scott] 16:32:08
Like, uh, somebody to…

[Scott] 16:32:11
input, like, points, and then you use the points. I'm not really…

[Scott] 16:32:15
Like, it's gonna be up to you guys for what do you need for your structural model to give good advice.

[Scott] 16:32:23
Like, do you just need a JSON and a question?

[Eleni Maglari] 16:32:23
So, with…

[Eleni Maglari] 16:32:26
So, if you have, let's say, adjacent, right, that has the layout and the copilot can identify

[Scott] 16:32:27
I don't know.

[Eleni Maglari] 16:32:34
which walls are load-bearing and shear walls, for example.

[Eleni Maglari] 16:32:38
And then from there, I extract the structural system, maybe…

[Eleni Maglari] 16:32:42
that's enough.

[Scott] 16:32:44
Maybe it… oh, I'd say that's probably good for now, but I would push you to think

[Scott] 16:32:50
That's analysis.

[Scott] 16:32:52
That's not designed yet. But maybe it's, I have this layout of the existing condition, I have this

[Scott] 16:32:59
layout of what I want it to change to.

[Eleni Maglari] 16:33:01
Okay, okay.

[Scott] 16:33:01
Tell me if it's good. Tell me if it works, or tell me if it's very expensive.

[Eleni Maglari] 16:33:07
But…

[Scott] 16:33:08
Or maybe make alternate suggestions that are close to the…

[Scott] 16:33:12
the new layout, but are maybe more, uh, better use of resources, or…

[Scott] 16:33:18
Um, less structurally impactful, things like that.

[Eleni Maglari] 16:33:21
But, sorry, one, just so that I understand. Let's say you have, like, one layout, and you have, like, the existing and the proposed, and, like, you do it. You have to do that on, like, I guess several files in order for that to understand or not.

[Scott] 16:33:36
Uh, not necessarily. You could start with the existing condition and a text prompt.

[Eleni Maglari] 16:33:41
Mm-hmm.

[Scott] 16:33:41
And then have the LLM edit the layout to match the text prompt, and then do the analysis.

[Scott] 16:33:47
Right. Like, there are…

[Eleni Maglari] 16:33:47
Okay.

[Eleni Maglari] 16:33:49
Because we're not training it.

[Scott] 16:33:50
There's different levels.

[Scott] 16:33:52
I don't… I don't think you can train in AI.

[Eleni Maglari] 16:33:52
that… that…

[Eleni Maglari] 16:33:56
Okay.

[Scott] 16:33:56
it's just… my opinion.

[Eleni Maglari] 16:33:58
Okay, okay.

[Scott] 16:33:58
Um, you can… you can fine-tune…

[Scott] 16:34:02
I mean, I guess you could… you'd spend the whole course training.

[Scott] 16:34:05
I wouldn't do that. Um, you could fine-tune, and then…

[Eleni Maglari] 16:34:05
Okay.

[Scott] 16:34:09
You could, um…

[Scott] 16:34:11
Like, if you had a lot of data, you could fine-tune it on the data, and then make it…

[Scott] 16:34:15
maybe work a little better, but…

[Scott] 16:34:17
Um, I wouldn't worry about that yet.

[Scott] 16:34:20
Just think about, like, inputs, what it does, and what it outputs.

[Scott] 16:34:24
And we can work from that.

[Rania Chihaoui] 16:34:29
So, Scott, um.

[Scott] 16:34:29
like, very, very high level.

[Scott] 16:34:31
Oh, sorry, go ahead.

[Rania Chihaoui] 16:34:32
Yeah, sorry, so I'm just… I'm, like, making sure, like, I'm understanding things, because it's really costing me a lot to understand.

[Rania Chihaoui] 16:34:38
Uh, so, we're, like, use, uh, comfort, uh, structure, form, um,

[Scott] 16:34:39
Yeah.

[Rania Chihaoui] 16:34:46
Uh, what else? Use? Yeah, I mentioned that.

[Scott] 16:34:49
Mm-hmm.

[Rania Chihaoui] 16:34:50
And so, all of those, like,

[Rania Chihaoui] 16:34:53
Inputs for us, or, like, they're gonna have our output.

[Rania Chihaoui] 16:34:59
Or how does this work?

[Scott] 16:35:00
Don't worry about that. Don't worry about that right now.

[Scott] 16:35:03
We have… we have a couple weeks later, we'll worry about that.

[Eleni Maglari] 16:35:04
Rania…

[Eleni Maglari] 16:35:06
And what we need to think is, if someone else, for example, does the form, that's gonna be an input for us.

[Eleni Maglari] 16:35:15
That's the only thing… yeah.

[Scott] 16:35:15
Just draw those… draw those boundaries.

[Scott] 16:35:18
And if they don't line up with another team,

[Scott] 16:35:21
Who cares right now? We can figure that out later.

[Rania Chihaoui] 16:35:29
the children.

[Rania Chihaoui] 16:35:31
But we will see in this weekend what we can do.

[Scott] 16:35:34
Can I just ask?

[Eleni Maglari] 16:35:34
Okay, I don't want…

[Scott] 16:35:36
Who is your user?

[Scott] 16:35:40
restructure team. Who is your user?

[Rania Chihaoui] 16:35:44
the, like, people.

[Scott] 16:35:47
Yeah, is it structural engineer? Is it architect?

[Eleni Maglari] 16:35:49
I think as an architect. I think he's an architect.

[Aditya Kossambe] 16:35:51
I think it's an architect.

[Scott] 16:35:52
Architect. Okay, so think about…

[Eleni Maglari] 16:35:53
An architect who wants to change the layout and doesn't want to talk to a structural engineer straight away.

[Rania Chihaoui] 16:35:59
Ah, okay, so…

[Scott] 16:35:59
So that… that should… that should be, like, one of your first slides.

[Aditya Kossambe] 16:36:00
Yep.

[Scott] 16:36:03
We're making a tool for architects who are not structural experts, but want to change an existing building.

[Eleni Maglari] 16:36:09
Mm-hmm.

[Scott] 16:36:11
Okay? And then the next slide will be…

[Scott] 16:36:13
Here are all of the things that our copilot can do to supplement what the architect already can do.

[Scott] 16:36:20
So, I think you're in the realm of…

[Scott] 16:36:23
Increasing the capabilities of an existing, you know, like,

[Scott] 16:36:28
job, or task.

[Scott] 16:36:30
So you're giving advice to the architect that…

[Scott] 16:36:34
would be an engineer.

[Scott] 16:36:38
So, start from there.

[Scott] 16:36:40
And then think about what advice would be useful, and…

[Scott] 16:36:43
what is possible to do from a computational perspective.

[Scott] 16:36:47
And sort of, like, build… like, if you're… if you're selling this,

[Scott] 16:36:51
to an investor? Like…

[Scott] 16:36:54
These are the people that are going to be using the product, these are… this is how it's going to help them.

[Scott] 16:36:58
Um, start from there, and then maybe things will be easier to…

[Scott] 16:37:02
Like, you'll have a good, solid, like, uh, direction to head.

[Rania Chihaoui] 16:37:10
One last question. Scott, who does the layout?

[Scott] 16:37:10
Does that help?

[Scott] 16:37:16
You will have to determine that.

[Scott] 16:37:20
That could be an input, or it can be something that you generate.

[Rania Chihaoui] 16:37:20
Okay.

[Rania Chihaoui] 16:37:25
It could be anything.

[Scott] 16:37:28
Uh, it's gonna be either an input to your copilot, or you generate the layout in the Copilot.

[Scott] 16:37:37
It seems like what you're… what you're suggesting is you would have it as…

[Rania Chihaoui] 16:37:37
So it's like…

[Rania Chihaoui] 16:37:43
It was like a renovation, yes, it should be an input, but, like, I mean, like, we're leaning more into the layout as an output of something.

[Rania Chihaoui] 16:37:51
Because it's, like, a result of a design, because if we're gonna do just a renovation, it's just gonna be analysis.

[Scott] 16:37:59
Maybe.

[Scott] 16:38:01
I don't want to… I don't want to design your project for you.

[Scott] 16:38:05
Maybe have a conversation and think about it, see what you got on Monday.

[Eleni Maglari] 16:38:12
Well, Phil, that was really helpful, I think.

[Eleni Maglari] 16:38:15
Not to say that we fully understand it still, but…

[Eleni Maglari] 16:38:19
like, the more we talk about it, the better.

[Scott] 16:38:26
What's up, Eduardo?

[Eduardo Martínez Toribio] 16:38:28
Yeah, I just wanted to ask, uh, about the output that we are expecting from the agent.

[Eduardo Martínez Toribio] 16:38:36
Does it necessary… does it have to be a specific type of… like, will it be…

[Eduardo Martínez Toribio] 16:38:42
the agent could reply in text, could…

[Eduardo Martínez Toribio] 16:38:46
create geometry, or does it have to create geometry, or…?

[Eduardo Martínez Toribio] 16:38:49
like…

[Scott] 16:38:52
Right now, right now, we're not requiring anything.

[Scott] 16:38:58
So you… you determine, as a group,

[Scott] 16:39:00
what makes the most sense as the output for your project?

[Scott] 16:39:04
And then we may push you to do more, or…

[Eduardo Martínez Toribio] 16:39:05
Okay.

[Scott] 16:39:08
less, depending on what you say, but…

[Scott] 16:39:12
We're not requiring…

[Scott] 16:39:15
text. We're not requiring you to output image.

[Scott] 16:39:18
You tell us what makes most sense for your project.

[Eduardo Martínez Toribio] 16:39:22
Great.

[Aditya Kossambe] 16:39:23
I think as of now, we are looking more at, say, tags, or, like,

[Eduardo Martínez Toribio] 16:39:24
Thank you.

[Aditya Kossambe] 16:39:30
ordering of certain input geometries which we work with.

[Aditya Kossambe] 16:39:34
And then probably we can move from there, like, into what we can do, more or less, from that point.

[Scott] 16:39:41
Yep. I like that.

[Scott] 16:39:42
I would say graphs are good things to have.

[Scott] 16:39:45
charts, you know, measurable… like, if you're doing a very technical workflow,

[Aditya Kossambe] 16:39:47
Yeah, yeah.

[Scott] 16:39:50
present that to the user in a useful way.

[Aditya Kossambe] 16:39:55
Yep.

[Scott] 16:39:58
And also very easy… very easy to go text to graph.

[Aditya Kossambe] 16:39:59
And we could also prop…

[Aditya Kossambe] 16:40:04
Correct. And also, we could have, like, in case, like,

[Aditya Kossambe] 16:40:07
someone is stuck in between two options, we could, like, do comparative analysis kind of stuff from…

[Scott] 16:40:12
Yeah, I like that.

[Aditya Kossambe] 16:40:13
that that could be a good visual as well, yeah.

[Scott] 16:40:16
I like that.

[Scott] 16:40:23
So, are we… we talked a lot about…

[Scott] 16:40:25
Group 1. Is there any other groups here?

[Scott] 16:40:28
I know Group 5 signed up, and…

[Eva Vasileska] 16:40:31
Yeah.

[Eva Vasileska] 16:40:33
That's me.

[Rania Chihaoui] 16:40:33
Scott?

[Scott] 16:40:34
Sushmitha from Group 4.

[Scott] 16:40:41
Eva, are you the only one from Group 5?

[Eva Vasileska] 16:40:43
I believe so, yeah.

[Scott] 16:40:45
Should we go over Group 5 quickly?

[Eva Vasileska] 16:40:49
Uh, yes, I'm, uh, on a similar level, basically just…

[Eva Vasileska] 16:40:54
scared and confused about any.

[Eva Vasileska] 16:40:56
I don't know where to start.

[Eva Vasileska] 16:40:59
With this…

[Eva Vasileska] 16:41:00
little… can you see my screen, right?

[Scott] 16:41:03
I can.

[Eva Vasileska] 16:41:04
So, this is supposed to be a little, like, focus of what our idea is about.

[Eva Vasileska] 16:41:11
So, we will have the layout as input. We will connect certain… we are the cost.

[Eva Vasileska] 16:41:17
group. We will connect a certain database, and the copilot's supposed to do this multiplication, and then get out, uh, something like a heat map, where we can see

[Scott] 16:41:17
Mm-hmm.

[Eva Vasileska] 16:41:28
or where the cost is concentrated in a layout.

[Eva Vasileska] 16:41:30
And then this type of advising, what if I change the floor?

[Eva Vasileska] 16:41:36
force, can I, uh…

[Eva Vasileska] 16:41:37
Oh, like, allow myself a new window, certain swaps between…

[Eva Vasileska] 16:41:41
Uh, between the costs.

[Eva Vasileska] 16:41:45
And then… that's it, basically. As inputs, we're supposed to take the quantity out.

[Eva Vasileska] 16:41:52
From Grasshopper.

[Eva Vasileska] 16:41:55
a database for our costs should be something we find online, like this, uh…

[Eva Vasileska] 16:42:04
Uh, you and, like, RSMeans?

[Scott] 16:42:06
Yep.

[Eva Vasileska] 16:42:06
And then we need to, uh, do the cost prediction by formula. This will be a simple multiplication.

[Eva Vasileska] 16:42:12
And then is where the LLM comes.

[Eva Vasileska] 16:42:15
If I'm right. To do this swapping.

[Eva Vasileska] 16:42:20
like, the elements should be the one that will suggest, if you change the finishes.

[Scott] 16:42:20
Mmm…

[Eva Vasileska] 16:42:27
Here, you can allow to build… you will be allowed to build something else somewhere.

[Scott] 16:42:33
Yeah, I think, um, you may end up with LLM

[Scott] 16:42:38
in multiple places. But, sure.

[Scott] 16:42:41
Yeah, I'm following. I agree.

[Scott] 16:42:44
I think you may have LLM on the database.

[Eva Vasileska] 16:42:44
No, that…

[Eva Vasileska] 16:42:48
to do… what?

[Scott] 16:42:51
to match, uh, the metadata in the layout to the metadata in the…

[Scott] 16:42:57
They might not match automatically.

[Eva Vasileska] 16:43:00
Aha, to see, okay.

[Scott] 16:43:03
But that's… that's just one part.

[Scott] 16:43:05
Um,

[Eva Vasileska] 16:43:16
Okay.

[Eva Vasileska] 16:43:19
Uh, I also had some, like, uh…

[Eva Vasileska] 16:43:22
I don't know how to start with that Grasshopper.

[Eva Vasileska] 16:43:26
this connection that you did with Eleni, I kind of joined later, so I'm not sure how it was done.

[Eva Vasileska] 16:43:31
Because, uh, where is it?

[Eva Vasileska] 16:43:35
I just opened the Grasshopper, and I don't know how… how do we connect?

[Scott] 16:43:38
Oh, no.

[Scott] 16:43:40
So much red.

[Eva Vasileska] 16:43:43
Yeah.

[Scott] 16:43:44
Alright, let's look.

[Eva Vasileska] 16:43:47
nothing is connected.

[Scott] 16:43:50
Ah, okay. You are…

[Eva Vasileska] 16:43:53
No, I just downloaded the files as raw files.

[Scott] 16:43:54
This is…

[Eva Vasileska] 16:43:57
And then try to open them, just to see what's happening before it starts something.

[Scott] 16:43:59
I know, I know, but this is…

[Scott] 16:44:01
is old… this is old.

[Scott] 16:44:03
One second. You're Team 5?

[Eva Vasileska] 16:44:07
Yep.

[Scott] 16:44:11
Yeah, this is the old, uh,

[Scott] 16:44:14
version of this.

[Eva Vasileska] 16:44:17
Okay.

[Scott] 16:44:20
Just hold on a second, I'm gonna open this online.

[Scott] 16:44:28
I just want to make sure that we have

[Scott] 16:44:30
Maybe I screwed up.

[Scott] 16:44:36
I don't think I did, but maybe…

[Eva Vasileska] 16:44:37
Probably I did. I will, like, reload stuff.

[Eva Vasileska] 16:44:40
But…

[Scott] 16:44:40
Oh, no, I did. I did. One second.

[Scott] 16:44:49
No, this is my fault.

[Scott] 16:44:52
So… can you close the file, please?

[Eva Vasileska] 16:44:58
Uh… yeah, sure.

[Eva Vasileska] 16:45:00
I mean, to close the entire screen share?

[Scott] 16:45:03
Uh, just… what was the, um…

[Scott] 16:45:07
What was Grasshopper?

[Scott] 16:45:09
You don't have to close Grasshopper completely, just close the, uh…

[Scott] 16:45:14
Uh, the file, the Team 5 working file.

[Eva Vasileska] 16:45:18
Okay.

[Scott] 16:45:42
Okay, can you pull, um…

[Scott] 16:45:44
go to GitHub Desktop and update your, uh…

[Scott] 16:45:50
Team 5 branch.

[Scott] 16:45:59
Did you not clone?

[Eva Vasileska] 16:46:03
No, I just downloaded the raw files.

[Scott] 16:46:05
Gotta clone. Uh…

[Scott] 16:46:09
Alright, we need to fix this. Um…

[Scott] 16:46:12
go to File.

[Scott] 16:46:16
So, everybody on the call…

[Scott] 16:46:20
Did everybody clone?

[Scott] 16:46:22
Can you just say in the chat?

[Eva Vasileska] 16:46:32
So I should open my team?

[Eva Vasileska] 16:46:33
Right?

[Scott] 16:46:33
No, no, not in here. Um…

[Scott] 16:46:36
Go here.

[Eva Vasileska] 16:46:46
Uh-huh.

[Scott] 16:46:50
And then, um…

[Scott] 16:47:06
Uh, no, no, no, add, add…

[Scott] 16:47:09
It's, like, add local, or something like that, add…

[Scott] 16:47:12
Or is there a clone? Don't listen to me. Clone.

[Scott] 16:47:17
I'm saying the wrong thing. Can't cancel, please.

[Eva Vasileska] 16:47:19
Okay, should I go back to the back and clone, right?

[Scott] 16:47:23
Quote

[Eva Vasileska] 16:47:24
Yeah.

[Scott] 16:47:25
Uh, yeah, you can do that.

[Eleni Maglari] 16:47:30
When someone teaches you something one way, you're used to only do it that way. I'm doing the same, Eva.

[Eleni Maglari] 16:47:37
I only clone that way. But you can do it from what he was showing it.

[Eva Vasileska] 16:47:38
Yeah, I…

[Scott] 16:47:51
We're being nice to you, because, uh, when I learned it, I had to use command line for everything.

[Scott] 16:48:01
Okay, so…

[Scott] 16:48:04
I don't need Visual Studio yet.

[Eva Vasileska] 16:48:07
Okay.

[Scott] 16:48:09
Just go Explorer.

[Eva Vasileska] 16:48:24
Should be this one, right?

[Scott] 16:48:27
Yeah, perfect.

[Scott] 16:49:04
Mmm

[Scott] 16:49:07
This is still around.

[Scott] 16:49:09
Oh, you're not in…

[Scott] 16:49:12
Team 5 for…

[Scott] 16:49:16
Can you close this file?

[Scott] 16:49:19
You can leave Grasshopper open, but just close…

[Scott] 16:49:25
Oh, you closed Rhino? Okay.

[Scott] 16:49:27
Go back to GitHub, please.

[Scott] 16:49:32
Uh, it's our GitHub Desktop.

[Scott] 16:49:38
Change to Team 5.

[Scott] 16:49:46
That's origin?

[Scott] 16:49:50
And then, can you click history?

[Scott] 16:49:53
Okay, 4 minutes ago, that's right.

[Scott] 16:49:56
Alright, now go back to Explorer Open Team 5 working.

[Scott] 16:50:02
And it should be correct.

[Eva Vasileska] 16:50:11
Where was that just here, right?

[Scott] 16:50:14
Uh, you just click this.

[Eva Vasileska] 16:50:15
Yeah.

[Eva Vasileska] 16:50:22
You should be inside this, right?

[Scott] 16:50:24
Yeah.

[Eva Vasileska] 16:50:53
Okay.

[Eva Vasileska] 16:50:58
So, now, how does this connect with the LM Studio?

[Scott] 16:51:03
Have you set up LM Studio with James?

[Eva Vasileska] 16:51:10
No?

[Scott] 16:51:11
You guys haven't gotten to that yet?

[Eva Vasileska] 16:51:14
What does it mean to set it up? I've downloaded it, and that's it.

[Scott] 16:51:19
Do you…

[Eleni Maglari] 16:51:20
download the, um, James… what James suggested for the…

[Eleni Maglari] 16:51:25
models.

[Eva Vasileska] 16:51:26
Yes. I…

[Eleni Maglari] 16:51:27
Okay, so you have it, then.

[Eva Vasileska] 16:51:28
I think… I think so.

[Scott] 16:51:30
And now, do the models run?

[Scott] 16:51:32
on your computer?

[Eva Vasileska] 16:51:35
No idea, I haven't tried anything.

[Scott] 16:51:36
Should we try? Uh, can you try this one?

[Scott] 16:51:41
Llama 3.1.

[Scott] 16:51:46
Oh, sorry, go here.

[Eva Vasileska] 16:51:46
I don't even know how to try it.

[Scott] 16:51:49
Go here.

[Scott] 16:51:51
Uh, new chat.

[Scott] 16:51:57
Uh, pick model.

[Scott] 16:52:01
Llama. Mm-hmm.

[Eva Vasileska] 16:52:02
This one.

[Scott] 16:52:06
Let's see what happens. Your computer may be…

[Eva Vasileska] 16:52:08
I click…

[Scott] 16:52:10
Yeah, run it.

[Eva Vasileska] 16:52:11
I need to load it, okay.

[Scott] 16:52:13
It all depends on how good your computer is.

[Eva Vasileska] 16:52:18
Should be good.

[Eva Vasileska] 16:52:20
I bought it just for this semester.

[Scott] 16:52:23
Okay, good. Um, and then just say hello or something?

[Scott] 16:52:28
Just to see. Okay, good, wow, very good, very fast.

[Eva Vasileska] 16:52:30
Oh,

[Scott] 16:52:33
Eleni, it's faster than yours.

[Eleni Maglari] 16:52:37
I'm happy.

[Scott] 16:52:39
Uh, can you get the hammer?

[Eleni Maglari] 16:52:40
how it works.

[Scott] 16:52:45
Okay, and then the plus?

[Scott] 16:52:49
And then edit MCP.

[Eva Vasileska] 16:52:54
Dangerous, okay.

[Scott] 16:52:55
Yeah, it's dangerous. Um, and then go back into Grasshopper and zoom in here.

[Scott] 16:53:04
And then right-click on that.

[Scott] 16:53:06
In the middle.

[Scott] 16:53:08
copy MCP.

[Scott] 16:53:11
And then go back to LM Studio.

[Scott] 16:53:13
And then paste it over.

[Eva Vasileska] 16:53:17
paste it where?

[Scott] 16:53:19
just replace all of this.

[Eva Vasileska] 16:53:25
Oh.

[Scott] 16:53:26
So…

[Scott] 16:53:29
Okay. And, uh, you can close MCP…

[Scott] 16:53:37
Okay, hit this…

[Eva Vasileska] 16:53:38
So, now we did the connection, and now I told him to build that sphere that Elena did before, it will build it.

[Scott] 16:53:46
Not yet.

[Scott] 16:53:49
Uh, so can you click the sidebar, please?

[Scott] 16:53:52
I want to see…

[Scott] 16:53:55
Uh, tools…

[Scott] 16:53:57
hit this, uh, button.

[Scott] 16:54:00
And then if you click the little arrow, it should tell you what tools.

[Scott] 16:54:04
Because your team isn't sphere, your team is Cube.

[Scott] 16:54:10
So you can ask it… you can ask it two questions.

[Eva Vasileska] 16:54:10
Oh, okay.

[Eva Vasileska] 16:54:14
Okay.

[Scott] 16:54:15
Should we try?

[Eva Vasileska] 16:54:17
Yeah.

[Scott] 16:54:19
Let's try.

[Eva Vasileska] 16:54:20
should I put something like, can you build me a cube, I don't know, 5x5x5?

[Scott] 16:54:26
Uh, well, it does volume and area.

[Scott] 16:54:28
So, um, you can ask it the volume and area of a cube…

[Eva Vasileska] 16:54:43
Okay? Something like this.

[Scott] 16:54:45
Yeah, let's see.

[Eva Vasileska] 16:54:53
drink. Um…

[Scott] 16:54:55
That's the model. The model screwed up.

[Scott] 16:54:57
But I fixed it, so…

[Scott] 16:55:00
You see it wants to call compute volume cube, and then it's asking you to

[Eva Vasileska] 16:55:08
Oh.

[Eva Vasileska] 16:55:10
Great.

[Scott] 16:55:12
Yeah. Good job.

[Eva Vasileska] 16:55:14
So, now, when we are setting up our tools, this connection with the LM Studio will be automatic.

[Scott] 16:55:24
Mostly.

[Scott] 16:55:27
Uh, can you go to the GitHub website?

[Scott] 16:55:29
For the repository?

[Eva Vasileska] 16:55:33
website, sorry.

[Scott] 16:55:34
Yeah, so we wrote this whole README.

[Scott] 16:55:39
Has anybody read it?

[Eva Vasileska] 16:55:42
I started, but I got lost and kind of give them.

[Scott] 16:55:45
Okay, um…

[Scott] 16:55:48
Just scroll down a bit.

[Scott] 16:55:51
So this is the part that I think pay attention to for now, the MCP Tools section.

[Scott] 16:55:56
But, uh, if you keep scrolling down…

[Scott] 16:56:01
You see, like, here you define…

[Scott] 16:56:04
how your tool is set up, and then keep going.

[Scott] 16:56:08
Um, and, you know, this is more tool definition.

[Scott] 16:56:11
Somewhere it talks about, um, ports.

[Scott] 16:56:14
And this is… this is the thing to keep an eye on. Uh, yeah, running this with Lit Server.

[Scott] 16:56:20
So, do you see this finding… finding Freeport?

[Eva Vasileska] 16:56:20
this part.

[Eva Vasileska] 16:56:23
Uh-huh, find a good one. Okay.

[Scott] 16:56:26
So, um, what this is basically saying is that you need to define what port your MCP is running on.

[Scott] 16:56:33
So, right now, we copied in MCP4 port 3001.

[Scott] 16:56:39
But maybe when you run it tomorrow, it won't run on 3001, it'll run on 3002.

[Scott] 16:56:44
So, this could… this could be something you have to check.

[Scott] 16:56:48
Like, if you're having air.

[Eva Vasileska] 16:56:51
Okay.

[Scott] 16:56:53
Does that make sense?

[Eva Vasileska] 16:56:57
Not really, I'm not understanding what a port is.

[Scott] 16:57:01
Uh, so it's like…

[Scott] 16:57:05
it's like the, um, networking inside your computer.

[Scott] 16:57:09
When two things talk to each other, they need to be on the same port.

[Scott] 16:57:12
And they're… yeah, they're just assigned kind of dynamic…

[Eva Vasileska] 16:57:13
Aha, okay.

[Eleni Maglari] 16:57:14
It's what we were doing…

[Eva Vasileska] 16:57:15
Yeah, we did that last…

[Eleni Maglari] 16:57:16
with Hops, you know, when you were trying to do the remote server?

[Eva Vasileska] 16:57:18
Yeah, yeah.

[Scott] 16:57:18
Yeah.

[Eva Vasileska] 16:57:21
Yes, yes, remember.

[Scott] 16:57:22
Except, uh, in that class…

[Eleni Maglari] 16:57:22
the, sorry, the local, yeah.

[Scott] 16:57:25
you had to, um, do it manually.

[Scott] 16:57:28
But we tried to do it automatic.

[Eva Vasileska] 16:57:33
But where are we controlling where the Grasshopper is connected? On which server?

[Eva Vasileska] 16:57:38
I mean, where can we see this number to see if it's good or bad?

[Scott] 16:57:41
Scroll down.

[Scott] 16:57:45
You just copy, and it will be correct.

[Eva Vasileska] 16:57:51
This, uh, MCP configuration is that number that should be the same.

[Scott] 16:57:55
Yeah, so if you're having problems, you may need to do that again.

[Eva Vasileska] 16:57:56
Okay.

[Eva Vasileska] 16:58:02
Okay, okay, we'll try.

[Scott] 16:58:06
But the LM Studio, we're only using that for maybe a week or two.

[Scott] 16:58:11
After that, we're gonna leave it behind and move into the agents.

[Eva Vasileska] 16:58:18
Okay, so for Monday, we're supposed to make our tools work

[Eva Vasileska] 16:58:24
this workflow.

[Scott] 16:58:25
Mm-hmm.

[Eva Vasileska] 16:58:25
Like, we put the question in the LM Studio,

[Eva Vasileska] 16:58:29
And the Grasshopper is supposed to be set up to do this calculation that is somehow useful for our copilot.

[Scott] 16:58:36
Yeah.

[Eva Vasileska] 16:58:37
Okay.

[Scott] 16:58:38
Exactly.

[Eva Vasileska] 16:58:39
Okay.

[Eva Vasileska] 16:58:42
Yeah, okay, great, I…

[Eva Vasileska] 16:58:44
I just needed to, like, understand these setups to start working. I haven't, like, started anything, but…

[Scott] 16:58:50
Yeah, and just to warn everyone,

[Scott] 16:58:52
Um, this is…

[Scott] 16:58:56
This is simpler than the configuration that you'll see on Monday.

[Scott] 16:58:59
So, make sure you're very familiar with how this works, so that you're not still…

[Scott] 16:59:05
figuring out the LM Studio port stuff.

[Scott] 16:59:07
Because it's gonna get more complicated.

[Scott] 16:59:11
Not too scary. I don't want to scare, but uh… just prepare.

[Eva Vasileska] 16:59:11
Yeah.

[Eva Vasileska] 16:59:17
Okay, yeah.

[Scott] 16:59:20
You'll all be experts in, like, a month.

[Eva Vasileska] 16:59:23
I kind of learned to live

[Eva Vasileska] 16:59:25
scared. All this.

[Eva Vasileska] 16:59:27
cluster, so…

[Eva Vasileska] 16:59:29
Oh, okay, great, thanks. I will try to, uh…

[Scott] 16:59:29
Okay.

[Eva Vasileska] 16:59:33
I cannot find… where is my stop share button?

[Scott] 16:59:37
Uh, can we go to Sushmita?

[Eva Vasileska] 16:59:38
Here's the queue.

[Sushmitha Ravi] 16:59:40
Yes, hi.

[Sushmitha Ravi] 16:59:43
If I can share.

[Eva Vasileska] 16:59:48
I'm sorry, I know I need to stop sharing, but I cannot find the stop share button.

[Scott] 17:00:11
I can't stop it. I'm not even…

[Eva Vasileska] 17:00:14
Am I a sharing or am I not?

[Scott] 17:00:14
I'm not an admin. You are, still.

[Eva Vasileska] 17:00:16
I feel… oh, okay.

[Eleni Maglari] 17:00:19
Your desktop is really clean. Wow.

[Eva Vasileska] 17:00:22
Yeah, it's a new computer, that's why.

[Eva Vasileska] 17:00:27
I'm sorry, I don't know where you go.

[Eva Vasileska] 17:00:29
Think yourself. Tai over.

[Eleni Maglari] 17:00:30
There you had it. There it is.

[Eva Vasileska] 17:00:37
No, I'm sorry, I'm just gonna leave the meeting.

[Eva Vasileska] 17:00:42
I… because that's the only thing, like, I'm seeing right now. Thanks.

[Scott] 17:00:42
Okay. If you have any questions, um, just put them in the studio chat.

[Eva Vasileska] 17:00:49
I will rejoin. Uh, thank you, thank you, and I'm sorry for this.

[Scott] 17:00:52
Yeah, no worries.

[Sushmitha Ravi] 17:00:57
I'm just going to share my screen.

[Sushmitha Ravi] 17:01:05
Is my screen visible?

[Scott] 17:01:08
Uh, it's… yes.

[Sushmitha Ravi] 17:01:11
Yeah, yeah. So, I think Daniel was here, I think he left. He has an issue with his system.

[Sushmitha Ravi] 17:01:16
But, uh, we were, uh, we started looking for the tools and, like, what are the constraints that decide, uh, boundaries can get, so we started listing all those tools and, like, input and output, all those stuff. And, uh, even we started trying it out,

[Scott] 17:01:29
Mm-hmm.

[Sushmitha Ravi] 17:01:32
But the only thing is, like, my system is AMD…

[Sushmitha Ravi] 17:01:38
CPU, and it does not support

[Sushmitha Ravi] 17:01:41
CUDA from NVIDIA.

[Sushmitha Ravi] 17:01:44
I don't know how to work with this. I tried to load all the models, and none of that is working. If you can just suggest me…

[Scott] 17:01:51
I… I have…

[Sushmitha Ravi] 17:01:51
any model which I could work.

[Scott] 17:01:52
I have AMD. It works for me.

[Sushmitha Ravi] 17:01:55
Oh. Oh.

[Scott] 17:01:57
So… hmm.

[Scott] 17:01:59
Even the 3.1?

[Scott] 17:02:01
Doesn't work?

[Sushmitha Ravi] 17:02:04
This one?

[Scott] 17:02:04
No, uh, long…

[Sushmitha Ravi] 17:02:05
Oh, okay, this one.

[Sushmitha Ravi] 17:02:10
it takes a few minutes, and it is… it just gives me some error.

[Scott] 17:02:21
And, um, you set this up with James?

[Sushmitha Ravi] 17:02:26
I actually, uh, had a support session with him today, but after this class.

[Sushmitha Ravi] 17:02:32
it just gives me this, uh…

[Scott] 17:02:33
Unknown!

[Scott] 17:02:34
unknown error.

[Sushmitha Ravi] 17:02:38
But if I can sh…

[Scott] 17:02:38
I…

[Sushmitha Ravi] 17:02:40
show you the runtime it is connected into my…

[Sushmitha Ravi] 17:02:47
But I don't know, I'm just not getting compatibility here under GPU.

[Scott] 17:02:48
No, it's connected… it's connected to GPU.

[Sushmitha Ravi] 17:02:54
Okay.

[Scott] 17:02:55
I mean, it's both. It's gonna be both.

[Scott] 17:02:57
And that's normal. Can you go to runtime?

[Sushmitha Ravi] 17:03:01
Okay, so sorry.

[Scott] 17:03:03
Back in the setting, yeah.

[Sushmitha Ravi] 17:03:04
Yes.

[Scott] 17:03:06
Here. Can you change this?

[Scott] 17:03:08
what options does it give you?

[Scott] 17:03:12
Try Vulkan.

[Sushmitha Ravi] 17:03:12
Depuentos.

[Sushmitha Ravi] 17:03:14
It works on the CPU, but it takes hell out of time, like, it just keeps…

[Scott] 17:03:17
Yeah, you don't want… you don't want to be debulking.

[Sushmitha Ravi] 17:03:21
This one?

[Scott] 17:03:22
Mm-hmm.

[Sushmitha Ravi] 17:03:25
Okay.

[Scott] 17:03:26
And then, um, I think your GPU isn't ROCm compatible.

[Sushmitha Ravi] 17:03:33
Sorry?

[Scott] 17:03:35
So, the ROCm, ROCm?

[Scott] 17:03:38
That was the one you were trying?

[Sushmitha Ravi] 17:03:41
Yeah, yeah, yeah.

[Scott] 17:03:41
I don't think you're… I don't think your GPU is ROCm.

[Sushmitha Ravi] 17:03:46
Uh, but I don't know, uh, that, uh, ROCm will not support my GPU, I guess, because of

[Sushmitha Ravi] 17:03:53
do… I have just 12 GB…

[Sushmitha Ravi] 17:03:56
VRAM? Is that okay?

[Scott] 17:03:59
That's okay for small models.

[Sushmitha Ravi] 17:04:00
to run.

[Scott] 17:04:03
Uh, try to load it.

[Sushmitha Ravi] 17:04:05
Okay.

[Scott] 17:04:10
So here, so here, 2.75.

[Sushmitha Ravi] 17:04:13
Mm-hmm.

[Scott] 17:04:15
that's smaller than 12, so we should be okay.

[Scott] 17:04:26
Are you on, like, a laptop, maybe?

[Sushmitha Ravi] 17:04:31
Sorry?

[Scott] 17:04:33
Are you on a laptop?

[Scott] 17:04:37
Like, your computer. Is it laptop? Is it desktop?

[Sushmitha Ravi] 17:04:41
Oh, it's a desktop, yeah, sorry.

[Scott] 17:04:44
Alright, try now. It loaded.

[Sushmitha Ravi] 17:04:47
Oh, okay.

[Scott] 17:04:47
Just say hello or something.

[Scott] 17:05:05
This is good. This is a good sign.

[Scott] 17:05:13
Uh, very slow, though.

[Scott] 17:05:17
To answer your query, I will use a tool, since you haven't provided a query.

[Sushmitha Ravi] 17:05:18
So, if I…

[Scott] 17:05:22
Alright, you can stop.

[Sushmitha Ravi] 17:05:25
Okay.

[Sushmitha Ravi] 17:05:28
But, uh…

[Scott] 17:05:30
Here, just stop the prompt.

[Scott] 17:05:31
It's just rambling.

[Sushmitha Ravi] 17:05:34
Okay.

[Scott] 17:05:34
Um, can we go back to your settings? I want to see, maybe we can…

[Scott] 17:05:39
Change some settings.

[Scott] 17:05:43
Uh, let's look at hardware first.

[Sushmitha Ravi] 17:05:47
Where should I go? Sorry.

[Scott] 17:05:49
Here.

[Sushmitha Ravi] 17:05:50
Okay.

[Scott] 17:05:53
I just want to check.

[Scott] 17:06:10
Okay, so your GPU?

[Scott] 17:06:13
is not compatible with ROCm.

[Sushmitha Ravi] 17:06:13
Mm-hmm.

[Scott] 17:06:16
on Windows.

[Scott] 17:06:18
It is compatible on Linux, but that doesn't help us, because we need to run Rhino.

[Scott] 17:06:25
Um, so stick with Vulkan, because Vulkan should work.

[Sushmitha Ravi] 17:06:27
Mm-hmm.

[Sushmitha Ravi] 17:06:30
Okay, so this is to conf…

[Scott] 17:06:30
Well, wait, but then zero… zero GPUs with multiple…

[Scott] 17:06:36
I think you're still actually…

[Sushmitha Ravi] 17:06:36
This is the configuration.

[Scott] 17:06:44
Vulkan should work, but it says that it's not working.

[Sushmitha Ravi] 17:06:48
Oh, huh?

[Sushmitha Ravi] 17:06:52
is there some problem the way I downloaded this LLM Studio, or something?

[Scott] 17:06:58
No. This is hardware.

[Sushmitha Ravi] 17:07:02
Mm-hmm.

[Scott] 17:07:03
Um… you can see here, it's 0 for your VRAM, but that's wrong.

[Sushmitha Ravi] 17:07:08
Mm-hmm.

[Scott] 17:07:09
It should be…

[Sushmitha Ravi] 17:07:09
Okay, ish.

[Scott] 17:07:12
It should be more.

[Sushmitha Ravi] 17:07:15
Hmm…

[Scott] 17:07:15
Oh, wait, no, I take it back. I take it away. No, it doesn't.

[Sushmitha Ravi] 17:07:16
It was so…

[Scott] 17:07:20
you don't have VRAM.

[Sushmitha Ravi] 17:07:23
Oh, but it was… it was showing before, right? Like, when I was…

[Sushmitha Ravi] 17:07:28
Sure.

[Scott] 17:07:28
Yeah, but ROCm is wrong.

[Sushmitha Ravi] 17:07:33
See, I can see, boot up.

[Sushmitha Ravi] 17:07:35
And my…

[Scott] 17:07:36
I know, but the ROCm isn't going to work.

[Scott] 17:07:39
Because, um…

[Scott] 17:07:41
it's not compatible.

[Scott] 17:07:43
And…

[Scott] 17:07:46
Do you have the AMD software installed?

[Scott] 17:07:49
It looks like you do.

[Sushmitha Ravi] 17:07:50
Yeah, yeah, yeah, yeah, I do.

[Sushmitha Ravi] 17:07:53
I was just trying to load this driver…

[Sushmitha Ravi] 17:07:56
which supports AI, but I don't know, it's just…

[Sushmitha Ravi] 17:07:59
like this from NR, so I don't know, I have to stop it, but I can just show you.

[Sushmitha Ravi] 17:08:06
You want to see AMD what?

[Scott] 17:08:08
Uh, it's like Adrenalin.

[Scott] 17:08:24
I think that you're, um…

[Scott] 17:08:28
your, uh, computer is just…

[Scott] 17:08:30
older processor.

[Sushmitha Ravi] 17:08:34
Hmm…

[Sushmitha Ravi] 17:08:51
Oh, it's just… just get into this. Maybe I'll just stop this.

[Scott] 17:09:08
I don't know, it could be bad to stop it.

[Sushmitha Ravi] 17:09:12
Oh, really?

[Scott] 17:09:15
Yeah.

[Sushmitha Ravi] 17:09:15
It's just saying that from one on, it's… it just didn't even move, basically.

[Sushmitha Ravi] 17:09:21
Okay, it's gone.

[Sushmitha Ravi] 17:09:24
Would it crash my system or something?

[Scott] 17:09:26
It could.

[Scott] 17:09:29
I would just be careful. But, uh…

[Sushmitha Ravi] 17:09:31
Okay.

[Scott] 17:09:35
I don't know, maybe you didn't install it.

[Scott] 17:09:37
At all.

[Scott] 17:09:39
So, if we install AMD Adrenalin, that might fix your, um…

[Scott] 17:09:46
your LM Studio.

[Sushmitha Ravi] 17:09:48
Okay, uh, is there any link you could share with me so that I can just install, or…

[Sushmitha Ravi] 17:09:55
If we can…

[Scott] 17:10:00
Yeah, uh, we can try.

[Sushmitha Ravi] 17:10:01
It's AMD.

[Scott] 17:10:03
But it should be… here. I'm gonna put it in the chat.

[Sushmitha Ravi] 17:10:04
Okay.

[Scott] 17:10:07
But you should just be able to use this…

[Sushmitha Ravi] 17:10:08
Okay.

[Scott] 17:10:10
Software.

[Sushmitha Ravi] 17:10:13
Mm-hmm.

[Scott] 17:10:13
Um, because I think you… you should be able to use Vulkan, but


```

## 2) Change Log

| # | Time | Speaker | Original | Corrected | Type | Confidence | Syllabus Anchor |
|---:|---|---|---|---|---|---|---|
| 1 | 16:41:17 | Eva Vasileska | co-pilot's | copilot's | syllabus-alignment | High | DESIGN COPILOTS |
| 2 | 16:22:56 | Aditya Kossambe | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 3 | 16:24:37 | Aditya Kossambe | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 4 | 16:25:21 | Aditya Kossambe | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 5 | 16:29:21 | Rania Chihaoui | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 6 | 16:31:22 | Scott | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 7 | 16:32:26 | Eleni Maglari | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 8 | 16:36:13 | Scott | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 9 | 16:37:28 | Scott | co-pilot | copilot | syllabus-alignment | High | DESIGN COPILOTS |
| 10 | 16:28:18 | Scott | Joao | João | consistency | High | Faculty |
| 11 | 16:12:57 | Eleni Maglari | LM studio | LM Studio | consistency | High | Not in syllabus |
| 12 | 16:58:25 | Eva Vasileska | LM studio | LM Studio | consistency | High | Not in syllabus |
| 13 | 16:19:31 | Scott | GitHub desktop | GitHub Desktop | consistency | High | Not in syllabus |
| 14 | 16:49:32 | Scott | GitHub desktop | GitHub Desktop | consistency | High | Not in syllabus |
| 15 | 16:43:22 | Eva Vasileska | grasshopper | Grasshopper | consistency | High | Hardware / Software requirements |
| 16 | 16:58:29 | Eva Vasileska | grasshopper | Grasshopper | consistency | High | Hardware / Software requirements |
| 17 | 16:41:52 | Eva Vasileska | Dougars Hopper | Grasshopper | mis-transcription | High | Hardware / Software requirements |
| 18 | 16:57:51 | Eva Vasileska | MTP configuration | MCP configuration | mis-transcription | High | Not in syllabus |
| 19 | 16:53:29 | Scott | MCT | MCP | mis-transcription | High | Not in syllabus |
| 20 | 16:12:57 | Eleni Maglari | MCP left | MCP Swiftlet | mis-transcription | Medium | Not in syllabus |
| 21 | 16:15:32 | Scott | split foot | Swiftlet | mis-transcription | Medium | Not in syllabus |
| 22 | 17:03:12 | Scott | Vulcan | Vulkan | mis-transcription | High | Not in syllabus |
| 23 | 17:03:26 | Scott | Rock M | ROCm | mis-transcription | High | Not in syllabus |
| 24 | 17:03:35 | Scott | Rock M | ROCm | mis-transcription | High | Not in syllabus |
| 25 | 17:06:13 | Scott | Rock M | ROCm | mis-transcription | High | Not in syllabus |
| 26 | 17:03:41 | Scott | RockM | ROCm | mis-transcription | High | Not in syllabus |
| 27 | 17:07:28 | Scott | Rockham | ROCm | mis-transcription | High | Not in syllabus |
| 28 | 17:07:36 | Scott | rock arm | ROCm | mis-transcription | High | Not in syllabus |
| 29 | 17:03:46 | Sushmitha Ravi | Rakhem | ROCm | mis-transcription | High | Not in syllabus |
| 30 | 17:03:35 | Scott | R-O-C-M | ROCm | consistency | High | Not in syllabus |
| 31 | 17:03:56 | Sushmitha Ravi | Viram | VRAM | mis-transcription | High | Not in syllabus |
| 32 | 17:02:47 | Sushmitha Ravi | DPU | GPU | mis-transcription | High | Not in syllabus |
| 33 | 17:01:41 | Sushmitha Ravi | CPU from, uh, Nvidia | CUDA from NVIDIA | mis-transcription | High | Not in syllabus |
| 34 | 17:08:08 | Scott | adrenaline | Adrenalin | mis-transcription | Medium | Not in syllabus |
| 35 | 17:09:39 | Scott | adrenaline | Adrenalin | mis-transcription | Medium | Not in syllabus |
| 36 | 17:09:39 | Scott | AMD, the Adrenalin | AMD Adrenalin | consistency | High | Not in syllabus |
| 37 | 16:10:27 | Eleni Maglari | Ms. Trele | Mistral | mis-transcription | High | Not in syllabus |
| 38 | 16:10:30 | Eleni Maglari | Google Gamma | Google Gemma | mis-transcription | High | Not in syllabus |
| 39 | 16:10:30 | Eleni Maglari | Metalama | Meta Llama | mis-transcription | High | Not in syllabus |
| 40 | 16:52:01 | Scott | Mama. Mm-hmm. | Llama. Mm-hmm. | mis-transcription | High | Not in syllabus |
| 41 | 16:07:31 | Eleni Maglari | towards the main | toward main | consistency | High | Not in syllabus |
| 42 | 16:07:39 | Eleni Maglari | Maybe I'm misunderstood. | Maybe I misunderstood. | typo | High | Not in syllabus |
| 43 | 16:07:51 | Eleni Maglari | Origin Team 1 | origin/Team 1 | consistency | Medium | Not in syllabus |
| 44 | 16:08:27 | Eleni Maglari | an explorer | in Explorer | mis-transcription | High | Not in syllabus |
| 45 | 16:08:27 | Eleni Maglari | C drive | C: drive | consistency | High | Not in syllabus |
| 46 | 16:17:07 | Eleni Maglari | Team01 working | Team 1 working | consistency | High | Not in syllabus |
| 47 | 16:18:07 | Scott | pull from Maine | pull from main | mis-transcription | High | Not in syllabus |
| 48 | 16:19:49 | Scott | French | Branch | mis-transcription | High | Not in syllabus |
| 49 | 16:20:07 | Scott | New folding. | New folder. | mis-transcription | High | Not in syllabus |
| 50 | 16:45:50 | Scott | C5 branch | Team 5 branch | mis-transcription | High | Not in syllabus |
| 51 | 16:46:03 | Eva Vasileska | I just didn't load the raw files. | I just downloaded the raw files. | mis-transcription | High | Not in syllabus |
| 52 | 16:02:27 | Daniel Shuai Zhang | Psyker | site curve | mis-transcription | Medium | Not in syllabus |
| 53 | 16:04:07 | Scott | Side Boundary Reader | Site Boundary Reader | mis-transcription | High | Not in syllabus |
| 54 | 16:03:08 | Daniel Shuai Zhang | the fully size coming out | the full site coming out | mis-transcription | Medium | Not in syllabus |
| 55 | 16:03:22 | Daniel Shuai Zhang | Because that one is the exists anymore. | Because that one doesn't exist anymore. | typo | High | Not in syllabus |
| 56 | 16:04:35 | Daniel Shuai Zhang | I got you to meet | I got what you mean | mis-transcription | High | Not in syllabus |
| 57 | 16:04:39 | Daniel Shuai Zhang | make it a wrong one | make it the wrong one | typo | High | Not in syllabus |
| 58 | 16:04:44 | Daniel Shuai Zhang | point of vectors | points or vectors | mis-transcription | High | Not in syllabus |
| 59 | 16:05:15 | Scott | Low Group 1. | Hello, Group 1. | mis-transcription | High | Not in syllabus |
| 60 | 16:13:58 | Scott | volume and area of the speed | volume and area of the sphere | mis-transcription | High | Not in syllabus |
| 61 | 16:14:09 | Eleni Maglari | area of a street | area of a sphere | mis-transcription | High | Not in syllabus |
| 62 | 16:14:40 | Eleni Maglari | run the chart | run the chat | mis-transcription | High | Not in syllabus |
| 63 | 16:16:40 | Eleni Maglari | old chart | old chat | mis-transcription | High | Not in syllabus |
| 64 | 16:16:17 | Eleni Maglari | Gong, you… gang… | Can you… can… | mis-transcription | Medium | Not in syllabus |
| 65 | 16:16:21 | Eleni Maglari | accumulate the volume | compute the volume | mis-transcription | High | Not in syllabus |
| 66 | 16:18:01 | Scott | Geometry bank | Geometry Bank | consistency | High | Not in syllabus |
| 67 | 16:18:45 | Scott | ScaleID | scale ID | consistency | Medium | Not in syllabus |
| 68 | 16:24:21 | Eleni Maglari | Zoal | João | mis-transcription | High | Faculty |
| 69 | 16:29:00 | Scott | work close to have these outputs | workflows to have these outputs | mis-transcription | High | Not in syllabus |
| 70 | 16:29:44 | Scott | see what draws us | see what João says | mis-transcription | High | Faculty |
| 71 | 16:34:29 | Rania Chihaoui | So, Scotland. | So, Scott, um. | mis-transcription | High | Not in syllabus |
| 72 | 16:34:38 | Rania Chihaoui | news, uh, comfort | use, uh, comfort | mis-transcription | High | Not in syllabus |
| 73 | 16:35:04 | Eleni Maglari | Iranada… | Rania… | mis-transcription | High | Not in syllabus |
| 74 | 16:38:46 | Eduardo Martínez Toribio | Great geometry | create geometry | mis-transcription | High | Not in syllabus |
| 75 | 16:39:15 | Scott | Click text. | text. | mis-transcription | Medium | Not in syllabus |
| 76 | 16:39:22 | Eduardo Martínez Toribio | Angry. | Great. | mis-transcription | Medium | Not in syllabus |
| 77 | 16:40:34 | Scott | Choose Mita on Group 4. | Sushmitha from Group 4. | mis-transcription | High | Not in syllabus |
| 78 | 16:40:41 | Scott | Ava, are you | Eva, are you | mis-transcription | High | Not in syllabus |
| 79 | 16:41:37 | Eva Vasileska | allowed myself a new window | allow myself a new window | typo | High | Not in syllabus |
| 80 | 16:42:04 | Eva Vasileska | ASMBs | RSMeans | mis-transcription | Medium | Not in syllabus |
| 81 | 16:42:33 | Scott | you may end up LLM. | you may end up with LLM | mis-transcription | Medium | Not in syllabus |
| 82 | 16:42:38 | Scott | multiple voices. | in multiple places. | mis-transcription | Medium | Not in syllabus |
| 83 | 16:58:29 | Eva Vasileska | our compiler | our copilot | mis-transcription | High | DESIGN COPILOTS |
| 84 | 16:51:10 | Eva Vasileska | Note? | No? | mis-transcription | High | Not in syllabus |
| 85 | 16:52:11 | Eva Vasileska | I need to look, okay. | I need to load it, okay. | mis-transcription | Medium | Not in syllabus |
| 86 | 16:56:57 | Eva Vasileska | fork is | port is | mis-transcription | High | Not in syllabus |
| 87 | 16:57:16 | Eleni Maglari | with hopes | with Hops | mis-transcription | High | Not in syllabus |
| 88 | 16:59:38 | Eva Vasileska | Here's the cue. | Here's the queue. | typo | Medium | Not in syllabus |
| 89 | 16:59:43 | Sushmitha Ravi | If I can change. | If I can share. | mis-transcription | Medium | Not in syllabus |
| 90 | 17:01:05 | Sushmitha Ravi | Fly screen visible. | Is my screen visible? | mis-transcription | High | Not in syllabus |
| 91 | 17:02:10 | Sushmitha Ravi | some editor | some error | mis-transcription | High | Not in syllabus |
| 92 | 17:03:46 | Sushmitha Ravi | my view | my GPU | mis-transcription | High | Not in syllabus |
| 93 | 17:03:53 | Sushmitha Ravi | 12GB | 12 GB | consistency | High | Not in syllabus |
| 94 | 17:04:10 | Scott | Sue here, 2.75 | so here, 2.75 | mis-transcription | High | Not in syllabus |
| 95 | 17:09:46 | Scott | your own studio | your LM Studio | mis-transcription | Medium | Not in syllabus |
| 96 | 17:10:01 | Sushmitha Ravi | It's A.M. | It's AMD. | mis-transcription | High | Not in syllabus |
| 97 | 17:09:15 | Sushmitha Ravi | it just didn't even move as thickly | it just didn't even move, basically | mis-transcription | Medium | Not in syllabus |

## 3) Flagged Items

### 1. [UNCERTAIN]
- Snippet: `Um, you mean… Dollar?`
- Likely fixes: Delaunay?, dollar?
- Note: The screen context is missing; the term could be a Grasshopper component, variable name, or literal word.

### 2. [UNCERTAIN]
- Snippet: `depraves the Costa one.`
- Likely fixes: previous cost one, previous Costa one
- Note: Likely a reference to a previous tool/name, but the exact visual label is not recoverable from audio alone.

### 3. [UNCERTAIN]
- Snippet: `Nutra.`
- Likely fixes: neutral, new chat
- Note: Single-word response with no reliable technical anchor.

### 4. [UNCERTAIN]
- Snippet: `Uh, the receipt again.`
- Likely fixes: the reset again, the request again
- Note: Could refer to resetting the chat or repeating the request.

### 5. [UNCERTAIN]
- Snippet: `Here, Ayak.`
- Likely fixes: Here, IAAC, Here, AI Studio
- Note: Likely a folder/repository label, but no visible screen context is available.

### 6. [UNCERTAIN]
- Snippet: `Depuentos.`
- Likely fixes: The options, Depends
- Note: Spoken response to a settings-menu question; no stable term can be verified.

### 7. [UNCERTAIN]
- Snippet: `this from NR`
- Likely fixes: this from AMD?, this from an error?
- Note: The phrase is too compressed to correct without the screen or audio.

### 8. [UNCERTAIN]
- Snippet: `this room`
- Likely fixes: this one, this file
- Note: Could refer to a file/window on screen; not a technical term.

### 9. [UNCERTAIN]
- Snippet: `with my name or with my group?`
- Likely fixes: with my name or with my group?, with my name or with my group's name?
- Note: Meaning is clear enough; not changed to avoid stylistic rewrite.

### 10. [UNCERTAIN]
- Snippet: `James… what James suggested for the… models.`
- Likely fixes: James's suggested models, the models James suggested
- Note: Not a technical mis-transcription; left as speaker phrasing.

## 4) Consistency Glossary

| Standardized form | Rule / source |
|---|---|
| DESIGN COPILOTS | Official studio title from syllabus. |
| MaCAD AI in Architecture Studio | Official course context/title line from syllabus. |
| AI | Capitalized acronym. |
| AEC | Capitalized acronym from syllabus. |
| Large Language Models / LLMs | Full term from syllabus; acronym standardized in transcript. |
| copilot | Standardized from co-pilot, following syllabus usage. |
| agentic systems | Syllabus term for AI systems that share cognitive load. |
| Agentic Behaviour | Official week/stage title in syllabus. |
| design agency | Keyword from syllabus. |
| collaborative systems | Keyword from syllabus. |
| multimodal AI | Keyword from syllabus. |
| Rhinoceros + Grasshopper | Official hardware/software requirement in syllabus. |
| Grasshopper | Capitalized tool name. |
| Rhino | Capitalized informal product name used in transcript. |
| Python | Capitalized programming language; syllabus requires Python 3.9+. |
| GitHub | Capitalized platform name. |
| GitHub Desktop | Capitalized app name. |
| main | Standard branch name; kept lowercase when referring to the branch. |
| branch | Git workflow term; standardized when misheard as 'French'. |
| LM Studio | Capitalized application name. |
| MCP | Standardized acronym for Model Context Protocol. |
| MCP server | Standardized course workflow term. |
| MCP Tools | Standardized repository/README section reference. |
| mcp.json | Standardized file name. |
| JSON | Capitalized data format acronym. |
| ROCm | Standardized AMD compute stack spelling. |
| Vulkan | Standardized graphics/runtime API spelling. |
| VRAM | Capitalized memory acronym. |