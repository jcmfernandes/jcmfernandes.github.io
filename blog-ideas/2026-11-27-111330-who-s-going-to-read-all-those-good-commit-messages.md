# Who’s Going to Read All Those Good Commit Messages?

_I used to think the useful life of a commit message mostly ended at pull request review, but AI has me reconsidering who might read it later, and how._

I still remember my first days at Talkdesk. Talkdesk was such a big school for me. I learned so much from Raul and Tiago, and I’ll always be grateful to them. One of those conversations from earlier in my career that I keep coming back to is the one about writing good commit messages. Yes, of course, write a good commit message. But who’s reading it?

In a pull request, I had a pretty good answer. Somebody is reviewing the change *now*. They can use the message to understand what I was trying to do. Six months later, though? Very few people are digging through the git history of a service to understand how it got here. At least, that wasn’t how I usually found my way around. There was somebody on the team who’d spent time in that part of the application. Sometimes that somebody was me. I could come back to the build system after six months and, okay, things had changed, but I knew my way around the house.

What’s interesting now is how much of the house can change while you’re away. I mean, fucking hell, you can ask an LLM to rewrite the thing in a different programming language. A change you would have expected to live through with the team can happen in days. Knowing your way around six months ago means something a little different then.

So I’m coming back around on the commit message, but not quite because I think we’re all going to start reading git logs. If you ask an AI to capture *why* a change was made, and the reason is actually in the commit, maybe later it can help you recover that reason. What interests me more than searching individual commits is doing a kind of projection out of them: what decisions, taken together, explain the system we have today? Ontologies, oh my god, there’s the buzzword. But that’s the question I’d want the thing to answer.

I don’t have a set-in-stone opinion here. I’d like to try it on a part of a service I remember well. Ask why it ended up that way, see which commits the answer comes from, and see whether I recognize the house.

## Notes to record next

- Find an old commit that still explains a decision.
- Try the history question on a service you remember.
- What did Raul or Tiago teach you that git wouldn’t tell you?
