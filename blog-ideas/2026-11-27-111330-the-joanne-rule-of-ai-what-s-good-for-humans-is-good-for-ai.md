# The Joanne Rule of AI: What’s Good for Humans Is Good for AI

_Before you ask whether your codebase is ready for agents, ask what happens when a new engineer joins the team._

I have this thing I’ve been calling the **Joanne rule of AI**: if something is good for humans, it’s good for AI. I mean this in a pretty ordinary software engineering sense. If a design pattern helps a team of engineers get their bearings and make a change, it helps a team of engineers using AI. And if it’s a team of agents? Yeah, it probably helps them too.

The way I think about an agent is that it’s a newcomer to your team. Except you keep hiring newcomers. So, okay, what’s onboarding like at your company? Can somebody get to the point where they feel at home in the codebase? Or do you keep having this conversation where someone says, “Yes, we do it like that here,” and nobody can quite tell them why?

The vice versa is true, too. Take stale documentation. You know that thing where you read an explanation, trust it, and spend the afternoon trying to reconcile what you’re seeing with something that hasn’t been true for six months? I see the same thing with AI. The problem wasn’t that the newcomer didn’t have enough information. We actually gave them a reason to go down the wrong rabbit hole.

I like tests as active documentation because they assert a behavior. Either they pass or they fail. But I don’t think the conclusion is, okay, throw away the text and just have tests. An agent can list the directories and get to “these folks are doing something like hexagonal architecture.” A person can do that too. What neither of them gets from the directory listing is why *this* team chose that shape for *this* application.

So that’s where I’d start. Sit with the next engineer who joins and pay attention to the moment they have to turn around and ask somebody a question. Especially if the answer is, “Oh yeah, you wouldn’t know that from looking at the code.” Whatever you do to make that moment better for the next person is probably going to make it better for the next agent. That’s the rule, really.

## Notes to record next

- Recall one onboarding question the code couldn’t answer.
- Describe a stale document that sent an agent down a rabbit hole.
- Where, if anywhere, does the Joanne rule break?
