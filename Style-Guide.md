# Style guide

## 1. Conclusion

Every model article on this wiki uses the same five sections. After a draft, reread the prompt on this page and revise until every rule is a yes. Keep the guide short. Add a rule only to block a failure that has already happened.

## 2. Claims

1. The reader gets the conclusion first, then numbered claims that point back into the body.
2. The body turns the mechanism into one concrete scene, and keeps facts, explanations, and inferences apart.
3. The summary adds no new facts. The first next action can be finished today. The Occam section only compresses.
4. Articles use public material. They leave out private repositories, machine-specific project paths, unpublished projects, and secrets.
5. The prompt may grow, under the same test as an article: shorter, checkable, and aimed at one real failure.

## 3. Body

Home, the sidebar, the header, and the footer are navigation. They do not use the five sections. A page that explains a model, a way to run one, or a choice uses these headings:

1. `## 1. Conclusion`
2. `## 2. Claims`
3. `## 3. Body`, ending with `### Summary`
4. `## 4. Next actions`
5. `## 5. Occam's razor`

The block below is the prompt to reread after writing. Revise against that block. The rest of this page explains it.

```text
You just finished a model explainer. Do not publish yet. Reread these rules and edit until each one is a yes.

1. The conclusion comes first. A reader who stops there can restate the claim in their own words.
2. Claims are numbered. Each one is supported in the body. The body has no long passage that belongs to no claim.
3. Separate facts, explanations, and inferences. Dates and sources go on numbers, ranks, prices, and memory figures. Mark an inference with "think of it as".
4. Use the Feynman method. Put the term in one concrete scene. Use one analogy, then return to the mechanism. Delete a sentence that does not change the meaning.
5. End the body with "Summary". It restates the conclusion in fewer words and adds no new fact.
6. Next actions start with a verb. The first one can be finished today.
7. Occam's razor is shorter than the conclusion and contains no new information.
8. Leave out private repositories, local project paths, unpublished projects, secrets, and accounts.
9. Say three things separately: what it is, how to run it yourself, and whether the license allows commercial use.
10. Commands come from the official docs, and the article names the day those docs were checked.
11. One article answers one question. Mention another model in one sentence and link to its article.
12. Reread the conclusion after editing. If the body changed the claim, change the conclusion.

To extend this prompt: one rule prevents one failure that already happened, and the rule includes a counterexample. Do not paste a single article's subject matter into the rules. Delete a rule that stops preventing anything.
```

Here the Feynman method is an editing order, not a slogan. Explain the draft to a sharp beginner, mark the sentence you cannot say clearly, replace that sentence with one scene, then cut the jargon. A sentence you cannot clarify and cannot delete means you do not understand it yet. Do not keep it.

Occam's razor here does not mean "make it as short as possible". If two statements support the same conclusion, keep the one with fewer assumptions. A leaderboard rank, a product slogan, and a second analogy are usually assumptions you can cut.

Three boundaries sit inside rules 3, 9, and 11. They are repeated so a revision can see them:

- Write the mechanism as a cause. The reader should be able to answer what changes in the output when the input changes.
- State the license as the range the official text names. A code license and a weight license are often different documents.
- Put failures in the body. Bent hands, confident wrong answers, and running out of memory are part of how the thing is used.

### Summary

After a draft, revise against the prompt above. The five headings stay fixed. Facts carry a date and a source. Private projects stay out. The prompt grows only when a new line blocks a real failure.

## 4. Next actions

1. After a draft, answer rules 1 through 12 against the article, then publish.
2. When a new failure shows up, such as a private path or a stale ranking stated as fact, fix the article first, then decide whether to add a rule.
3. Write a new rule as one instruction, with one counterexample under it. Reread the prompt and delete any older sentence that repeats the new rule.
4. Update this wiki in its own Git repository: `gh repo clone junhey/junhey.wiki`, commit on `master`, and push. GitHub renders `_Sidebar.md` and `_Footer.md` on every page, and does not render `_Header.md`. The masthead lives at the top of the sidebar. Do not paste navigation into each article.
5. After every five articles, reread the prompt and delete any rule that no longer blocks a failure.

## 5. Occam's razor

Open with the conclusion and numbered claims. The body only supports those claims, then says them again in fewer words. Reread this prompt before publishing. Leave private projects out.
