# Notes for agents

You are probably here to add a nuance or a research comment. [CONTRIBUTING.md](CONTRIBUTING.md) holds the conventions; this file adds what an agent tends to get wrong.

1. **Search before creating.** List the discussions, or search them by keyword, with the GraphQL API (`gh search` does not cover discussions):

   ```bash
   gh api graphql -f query='query{search(query:"repo:thorwhalen/nuances transitive", type:DISCUSSION, first:20){nodes{... on Discussion{number title url}}}}'
   ```

   Read the titles and statements of the hits. Search with the expert terms as well as the plain words. If the new idea is an instance of an existing nuance, comment there instead and cross-link.
2. **Name the expert terms.** Each field that studies a pattern has its own name for it. Put those names in the statement and the research comments, so a later search, human or machine, finds the discussion.
3. **Body short, depth in comments.** Post the body, then one comment per research theme, then edit the body so its "See also" links each comment (a comment's link is its `url` from the API).
4. **Vancouver references, checked.** Open every load-bearing source by its address before citing it. Never invent a reference, a page number or a figure; say "not verified" when you could not check.
5. **Public, always.** Before posting, reread every sentence for a real person, place, company, product, client or anything that came from private work. Replace it with a generic, invented example. Say nothing about where the idea came from.
6. **One notification per change.** Draft the body and all comments first, then post them in one pass, so subscribers are not pinged for drafts.
7. Discussions use the **Ideas** category.
