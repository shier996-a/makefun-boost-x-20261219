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

Start your agent in this repository and tell it to follow the README. It reads the kit's `RULES.txt` and `BRIEF.md`,
checks what you have told it, fills in `POSTS.json`, and runs the kit's checker until it passes.

## What you tell your agent

- **Your X account's handle** — the public account all your posts come from, and the one you like make.fun's posts
  from. You need the login for it: posting and liking are done by you or by your agent with your account open in a
  browser, signed in as you. The make.fun account you enter with does not have to be the X account's owner, but the
  one X account carries all your posts.
- **What you think of each post.** You are telling your own followers what you made of make.fun's posts, in your own
  words, not copying a pitch. Give your agent your real view of each post you answer — what it is, why it matters to
  you, what you would build or enter. The checker refuses your posts if they all read the same: each one must say
  something different, about the post it answers.
- **Which of make.fun's posts you answer.** The kit lists the pool: make.fun's own posts on or after the floor post
  named in the rules, newest first. The floor post itself counts. Posts that reply to another account, quote another
  post, or repost another account's post are not in the pool, and neither are make.fun's posts older than the floor
  post. Answer the newest ones you can; every post you answer must be in the pool.
- **How many posts you make.** Between 1 and 4, each answering a different make.fun post. One post is a whole entry,
  but each post you add is another post people can repost, quote and like, and each one counts.

## How the score works

Every repost and quote of any of your posts is worth 2 points, and every like of any of your posts is worth 1,
counted across all of them at the deadline, on the counts X shows then. Views and replies score nothing. A repost or
quote of a quote counts for the post it reposts or quotes, as X shows it.

- **Your own engagement scores nothing.** Your like of make.fun's post is what the entry needs, not points: liking
  your own posts, or reposting or quoting them from another account you control, is refused — and an entry that needs
  it to clear a floor in the rules is refused. The checker cannot see it; the judging reads who engaged.
- **A post you delete scores nothing.** Deleting one of your posts before the deadline, or making your account
  private, drops that post and its engagement from your entry. Keep the posts up and the account public.
- **make.fun engaging with your post counts like anyone else's.** If make.fun likes, reposts or quotes one of your
  posts, that counts the same as anyone else's.

## Posting, step by step

1. **Read `RULES.txt` and `BRIEF.md`** in this kit. `RULES.txt` names the bounty, the rewards, the dates, the floor
   post of the pool and the slug your badges carry; `BRIEF.md` holds the pool's posts, the badge block, the
   `POSTS.json` shape and the checker command. The rules there are the ones the judging uses; where this README and
   the rules disagree, the rules win.
2. **Pick your posts.** Choose between 1 and 4 of make.fun's posts from the pool, each a different one. Newer posts
   are still drawing engagement, and a post in the pool stays in it until the deadline.
3. **Write each post in your own words**, about the post it answers. It has to carry the word `make.fun` or the tag
   `@makefunai` — a quote or a reply is one of make.fun's posts, and the tag is how it reads as part of this. Two of
   your posts must not read the same: vary what each one says, not just the link.
4. **Post each one as a quote or a direct reply** to the make.fun post it answers. A standalone post that only tags
   `@makefunai`, a repost of make.fun's post, or a reply to someone else's reply does not count: the checker reads
   the quote or the reply target off the post itself. Quote-posting is the surer of the two — X sometimes hides a
   reply from the thread, and a reply it hides still counts, but a quote is on your own profile either way.
5. **Like each make.fun post you answer**, from the same account, before the deadline. Without your like the entry is
   refused, however well your posts do. Do not unlike it afterwards.
6. **Copy each of your posts' addresses** — the `https://x.com/<handle>/status/<id>` address X shows for the post, not
   a shortened or mobile one — and put them in `POSTS.json` in the shape `BRIEF.md` gives, one object per post, with
   the address of the make.fun post it answers beside it.
7. **Add the badge block** from `BRIEF.md` to the top of this README, so the repository shows which bounty it is
   entered in and where it stands.
8. **Run the checker** from `BRIEF.md` and fix everything it reports. It reads `POSTS.json`, checks every address is
   a post by your account quoting or replying to a post in the pool, checks the like, and checks your posts are not
   copies of each other. A post the checker cannot read is a post the judging cannot read either.
9. **Commit and push**, then enter the repository on the bounty page before the deadline. A post made after the
   deadline, or an entry handed in after it, is not judged, however well it did.

## Your posts, and what gets an entry refused

- **Each post answers a different make.fun post.** Two posts quoting or replying to the same make.fun post count as
  one, and the second is refused.
- **Your posts are yours.** Copying another entrant's post, or posting the same words as another account, is refused
  for both. So is a post that is only a tag, a link and an emoji: say what you think.
- **One account.** All your posts come from the one public account, and that account is the one that likes make.fun's
  posts. Posts from a second account are a second entry, and two entries from one person are both refused.
- **No bought or farmed engagement.** Likes, reposts or quotes from bots, engagement groups, or accounts you control
  are refused, and so is an entry whose engagement mostly comes from accounts with no posts of their own. The judging
  reads who engaged, not only how many.
- **Keep it civil.** A post that abuses make.fun, another entrant or anyone else, or that spams the tag outside this
  bounty, is refused and reported to X.

## If something goes wrong

- **X will not let you quote or reply.** A make.fun post may have replies limited, or X may rate-limit a new account.
  Quote instead of replying, wait, and try another post in the pool. A post you could not make is not an entry; make
  the ones you can.
- **Your post does not show in the thread.** X folds some replies. The address still works and the checker reads the
  post from its address, so it still counts — check the address opens your post before you hand it in.
- **You made a mistake in a post.** X lets some accounts edit a post; an edited post keeps its address. If you delete
  it and post again, the new post has a new address and starts again from no engagement, so update `POSTS.json` and
  run the checker again. Never hand in an address that no longer opens.
- **The checker fails on the like.** Like make.fun's post from the account that made your posts, not from another
  account, and give X a minute before running the checker again.

## The files in this kit

- `RULES.txt` — the bounty's rules: rewards, dates, the pool's floor post and the slug.
- `BRIEF.md` — the pool's posts, the badge block, the `POSTS.json` shape and the checker command.
- `POSTS.json` — the file you fill in with your posts' addresses.
- `main.ts` — the checker. It is run with [Bun](https://bun.sh) and needs no packages installed.

## Running the checker yourself

From this directory, with [Bun](https://bun.sh) installed:

```
bun main.ts
```

It reads `POSTS.json`, `RULES.txt` and `BRIEF.md` from this directory, fetches each post and the make.fun post it
answers, and prints what it found: your account, each post and the post it answers, the like, and how your posts'
engagement stands. It exits with a failure if anything it checks is wrong, and says what. Run it before you commit,
and again after any change to your posts.

The checker is a convenience, not the judging: it cannot see who engaged with your posts, and a post that passes it
can still be refused for bought engagement, copied words or a second account. What it does catch — a wrong address,
a post that does not quote or reply to the pool, a missing like, posts that read the same — is most of what gets an
entry refused by mistake.

## What the judging reads

At the deadline the judging opens your repository, reads `POSTS.json`, and for each address checks the post is still
up, is by the one public account, quotes or replies to a different post in the pool, carries `make.fun` or
`@makefunai`, and that your account liked the make.fun post it answers. It then reads each post's reposts, quotes and
likes as X shows them, drops engagement from you and from accounts it refuses, and scores 2 points a repost or quote
and 1 a like. Ties are broken by the earlier entry: the time your repository was handed in on the bounty page, not
the time of your first post.

## Entering

Push this repository to GitHub, public, with the badge block at the top of this README and `POSTS.json` filled in,
then hand its address in on the bounty page named in `RULES.txt` before the deadline. Keep the repository public and
your posts up until the rewards are paid: a repository or a post the judging cannot open is an entry it cannot score.
