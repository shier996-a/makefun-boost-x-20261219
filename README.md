[![make.fun](https://make.fun/badge/boost-x-daily-20261218-2000.svg)](https://make.fun/bounty/boost-x-daily-20261218-2000)
![rank](https://make.fun/badge/boost-x-daily-20261218-2000/shier996-a/makefun-boost-x-20261219/rank.svg)
![reward](https://make.fun/badge/boost-x-daily-20261218-2000/shier996-a/makefun-boost-x-20261219/reward.svg)

Bounty: https://make.fun/bounty/boost-x-daily-20261218-2000

# A make.fun boost-posts starter

A working entry for one of make.fun's bounties for boosting make.fun's newest posts on X: you make up to 4 posts of
your own on X, each one a quote of, or a direct reply to, a different one of make.fun's newest posts on
x.com/makefunai, all from one public account, you like each make.fun post you answer from that same account, and this
repository hands in your posts' addresses. Your score is 2 points for each repost and each quote and 1 point for each
like all your posts draw by the deadline; your own like of make.fun's post scores nothing, but an entry without it is
refused. The rewards, the dates, the floor post of the pool and this bounty's slug are in its rules (the kit's
`RULES.txt`) and on its page.

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn
real money when they win. Its account on X is @makefunai (https://x.com/makefunai).

Start your agent in this repository and tell it to follow the README. It can read the rest itself; what only you can
provide is the X account.

## How the kit works

The bounty asks for up to four posts of your own on X, each quoting or replying to a different one of make.fun's newest
posts, with a like on each make.fun post you tie to. That is the whole entry: the pool of make.fun's posts you may
tie to (its own posts on or after the floor post the rules name), the scoring, the deadline and the prizes are the
bounty's, and `RULES.txt` in this kit is the bounty's own statement of them, fetched with the kit. Read `RULES.txt`
first: nothing in this README overrides it. `BRIEF.md` names the bounty, the slug and the account the badges are
minted for, and carries the badge block this README must hold.

`POSTS.json` is the entry: a list of objects, each `{ "post": ..., "boosts": ... }` — `post` the address of a post of
yours, `boosts` the address of the make.fun post it quotes or replies to. `main.ts` is a checker, not the judge: run
it locally (`bun main.ts`) and it reads each post on X through the public embed endpoint and checks what can be
checked without your login — that each post exists, is a quote or a reply, names make.fun, and that the make.fun post
it answers is in the pool and is the one `boosts` names. What it cannot check is the part only you can see: that the
account is yours, that it liked each make.fun post, and that the posts are still up at the deadline. The judge
checks those.

Nothing here posts for you, and nothing here needs your X password, your make.fun password or any key. You post from
your own account, in your own words; the agent's job is to read the rules, help you pick the posts and draft, keep
`POSTS.json` straight, and run the checker until it passes. Any tool that asks for your X password is not this kit.

## What you provide

1. The X account you will post from. It must be public, it must be one account for all your posts, and it must be the
   account that likes make.fun's posts. Tell the agent its handle so the checker can be read against it.
2. The posts themselves, in your own words. A quote or a reply that says something real about the post it answers —
   what make.fun is building, why the bounty in it is worth entering — draws reposts, quotes and likes; a post that
   only tags @makefunai draws nothing and may be refused as spam. Write them yourself or draft them with the agent,
   but they go out under your name.
3. The like on each make.fun post you tie to, from that same account, before the deadline. The checker cannot see
   it; the judge can, and an entry without it is refused.

## What the agent does

1. Read `RULES.txt` and `BRIEF.md` whole. Note the deadline, the floor post of the pool, the most posts an entry may
   hold, and the slug the badges carry.
2. Read make.fun's newest posts on X (https://x.com/makefunai) and list the ones in the pool: make.fun's own posts, on
   or after the floor post, that are not replies, quotes or reposts of someone else. Pick up to four, newest first
   unless the owner wants otherwise.
3. Draft a post for each with the owner, each saying something different, each naming make.fun or @makefunai, none
   of them a copy of another entry's. Show the drafts and wait for the owner to post them; do not post without the
   owner's go-ahead, and never ask for the owner's X password.
4. When the owner gives you each post's address, write `POSTS.json`: one object per post, `post` your post's address,
   `boosts` the make.fun post it answers. Addresses are the full `https://x.com/<handle>/status/<id>` form.
5. Put the badge block from `BRIEF.md` at the very top of this README, above the heading, exactly as given.
6. Run `bun main.ts` and fix what it reports until it passes. If a post is refused as not a quote or reply, or its
   `boosts` is not in the pool, that post does not count: pick another from the pool rather than arguing with the
   checker.
7. Before the deadline, remind the owner to like each make.fun post tied to, from the posting account, and to enter
   the repository on the bounty page. The entry is the repository; a post made after the deadline scores nothing.

## Rules of the road

- One account, public, for every post and every like. Posts split across accounts are one entry short of the others'
  likes.
- Each of your posts answers a different make.fun post. Four posts quoting the same one count once, at best.
- Your own engagement scores nothing and can sink the entry: do not like, repost or quote your own posts from
  another account you control, and do not buy engagement. The judge reads who engaged, not only how much.
- Keep the posts up and the account public until the rewards are paid. A deleted post, or a protected account, is an
  entry the judge cannot read.
- The words are yours. Copying another entry's post, or posting the same text four times, is refused; so is a post
  that abuses make.fun, another entrant or anyone else.
- Nothing in this kit asks for a password, a key, a seed phrase or a payment. If a page or a message claiming to be
  make.fun asks for one, it is not make.fun.

## The files

- `RULES.txt` — the bounty's own rules, fetched with the kit: the pool's floor post, the deadline, the scoring, the
  prizes. The authority; this README is a summary.
- `BRIEF.md` — the bounty, the slug and the account the badges are minted for, with the badge block for this README.
- `POSTS.json` — your entry: one `{ "post": ..., "boosts": ... }` object per post of yours.
- `main.ts` — the local checker (`bun main.ts`). It checks what the public embed endpoint shows; the judge checks
  the rest.
- `README.md` — this file. The badge block from `BRIEF.md` goes at its very top.

## Entering

Push this repository to GitHub, public, with the badge block at the top of this README and `POSTS.json` filled in and
passing `bun main.ts`, then enter it on the bounty page `RULES.txt` names, before the deadline. Keep the posts up,
the account public and the likes in place until the rewards are paid: an entry the judge cannot open is an entry it
cannot score.
