## 🎫 Issue

<!-- The Jira ticket this PR resolves. One line, no commentary. -->
[TICKET-XXX](https://example.atlassian.net/browse/TICKET-XXX)

## 🕐 Urgency
<!-- Level of urgency of the PR, to inform the reviewer how soon the author expects a review. Can be: Blocker, Critical, Release Requirement, or Nice to Have --> 

## 📖 Context

<!--
Plain sentences only, no lists or tables: this is what Slack previews show.
Say what this touches and in which environment (dev, staging, prod or global),
then why: the problem it solves or the capability it adds.
A few sentences, not a restatement of the diff.
-->

## 📝 Changes

<!--
One bullet per logical change, not per file. Don't repeat Context.
Name the roots, modules or workflows touched, and anything that behaves
differently after merge.
-->
-

## 🔍 Review focus

<!--
The two or three places a reviewer should read closely, as path/to/file:line,
each with one line on why. Then anything you're unsure about, said plainly.
-->
-

## 🔗 Dependencies

<!-- PRs, repos or pinned version bumps this depends on or blocks. Write "None" if there are none. -->
- None

## 🧪 Testing

<!--
Evidence this is safe to merge: link CI runs and describe anything you ran yourself.
Say what you did NOT verify. Don't claim manual testing beyond what you ran.
-->

## ↩️ Rollback

<!--
How to undo this after release. Say so if a plain revert won't restore the
previous state (data migrations, firmware already on robots).
-->

## 🤖 Authorship

<!--
One line, matching the Assisted-by trailer on your commits.
Write "Human only" if no agent was involved.
-->
Agent: <model + version> via <harness + version> · Reviewed by: @<handle>

<details>
<summary>Prompt and transcript (optional)</summary>

<!--
Include when an agent wrote most of the change: the prompt that started the
session and the key moments (decisions, corrections, dead ends), or a link to
the stored session. Redact secrets, account IDs and customer/patient data.
-->

</details>

## ✅ Author checklist

<!--
For the human who owns this PR. Keep it in draft until every box is ticked.
Agents: never tick these boxes.
-->
- [ ] The title follows `TICKET-XXX: <effect of the change, one sentence or less>`
- [ ] I've read the title and full description, and every claim matches the diff
- [ ] As a human, I personally guarantee the quality and accuracy of this code diff
- [ ] Nothing here (description, transcript or code) contains secrets, account IDs or customer/patient data
- [ ] I've added a link to this PR on the Jira ticket

## 🔀 Merge checklist

<!--
For the author, before merging. An agent may tick these.
Skip the last item for release merges.
-->
- [ ] The branch is rebased onto the latest `main`, with conflicts resolved
- [ ] The history is linear, and every commit message is meaningful
- [ ] The latest commit is passing all CI checks
- [ ] I'll rebase-merge, or squash-merge if the commits can't stand on their own

## 🚦 Release validation

<!--
Steps the release captain runs to validate this PR together with the rest of
the release, each with its expected outcome. These are copied into the release
checklist. Write "None" if there are none.
-->
- [ ] **<Check name>:** run
      ```sh
      foo
      bar
      ```
      **Expected:** returns `true`
- [ ] **<Other check name>:** run
      ```sh
      baz
      ```
      **Expected:** publishes a ROS message with `<these values>`
- [ ] **<Behaviour name>:** drive the robot manually by <how>
      **Expected:** <what you should observe>

