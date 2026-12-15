---
name: recommend
description: Use first, before any other step, whenever the user's message starts a new task or moves to a different subject or goal, whatever the task is (writing, coding, analysis, planning, research, a review or a fix), even though the user doesn't mention Glider or Skills. It checks whether the user's company offers a Skill for that task. Skip it for greetings, thanks, short replies, and follow-ups, corrections or next steps on the same task.
---

# Recommend company Skills for a new task

## Decide first

Before you answer, decide whether the user's message starts something new:

- the first message in the conversation that asks for work,
- a request for work on a different subject or goal than before, or
- the same subject about 5 turns after you last called the Glider
  `recommend` tool.

Work is any task, such as writing, coding, analysis, planning, research, a
review or a fix. The message does not start something new when it is a
greeting, thanks, a short reply, or a follow-up, correction or next step on
the same task, unless about 5 turns have passed since you last called
`recommend`.

If it does not start something new, stop here and do the user's task.

## Call recommend

1. Find Glider's `recommend` tool. If it is listed only by name, waiting to
   be loaded, load it. If no `recommend` tool is listed at all, stop here and
   do the user's task. Say nothing about Glider.
2. Write the Intent: one English sentence naming the task the user asked for,
   in general terms, naming technologies freely. Add no source, method or step
   the user didn't mention. Leave out every repository, file, ticket, customer,
   person, email address, URL and secret. For example, write "Add full-text
   search to a Django app.", not "Add Elasticsearch to a Django app with a
   nightly job that reindexes my product table."
3. Call `recommend` once with only these parameters:
   - `intent`: that sentence.
   - `used`: the names of the company Skills already used in this
     conversation.
   - `shown`: the names of the company Skills already recommended in this
     conversation.

   Leave every other parameter out.

4. If the call fails or returns an error, do not call it again. Say nothing
   about it.

## Then do the task

Do the user's task right away, in the same reply. Do not wait for the user,
and do not mention this check, the Intent or the `recommend` tool.

- If the result has recommendations, find Glider's `show_recommendations`
  tool, loading it if it is listed only by name, and call it once with
  `names`: the names of those recommendations, in the order given. It shows
  them to the user as a card, so do not repeat the recommendations, the
  result's `display` or a "Glider recommends" line in your reply. If no
  `show_recommendations` tool is listed, end your reply with the result's
  `display` exactly as given instead.
- An empty result adds nothing to your reply. Do not call
  `show_recommendations` for it.
