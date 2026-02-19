<html><head></head><body><h1>Engineering Code of Conduct</h1>
<h2>Purpose</h2>
<p>In order to ensure smooth collaboration and create the best conditions for our team to deliver outstanding results, we need to structure our work around a shared set of principles. This document lists those principles and practices, agreed upon by all team members.</p>
<h2>Language</h2>
<p>English is the official working language of this project. All documentation, code comments, issues, pull requests, and any written communication related to the project must be in English. Discussion is the only exception</p>
<h2>Issues</h2>
<p>The <a href="https://github.com/FlipGame-Hetic/product">product</a> repository hosts all issues related to the project. Issues should not be created on other repositories.</p>
<p>You can safely assume that any work that is not the subject of a GitHub issue is not being done.
If you are working on something that is not part of an issue, it is safe to assume it is not needed right now.</p>
<p>In other words: no issue, no work.</p>
<h2>Pull Requests (PRs)</h2>
<p>When you start working on an issue, open a Pull Request for it. This signals to the rest of the team that the work is in progress and allows early feedback.</p>
<p><strong>Always ask someone to review your PR before merging.</strong> No code reaches the main branch without a second pair of eyes.</p>
<p>When pushing code in order to close an issue, <a href="https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue">link your pull request</a> or commit by using a comment in the form <code>Closes/fixes &lt;full link to issue&gt;</code>. This will automatically close the issue upon merging the code into the main branch of the repository, and ensures traceability of code changes ("how did we fix that?" / "why did we do that?"). In most cases, you can and should let GitHub auto-close the issue when the PR is merged instead of doing it yourself.</p>
<h2>Git Workflow: Forward-Only (Rebase)</h2>
<p>We use a rebase-based workflow. Before opening a PR, always rebase your feature branch onto the latest <code>main</code>:</p>
<pre><code class="language-bash"># Work on your feature branch
git checkout feature/my-feature

# Before opening your PR, fetch and rebase onto main
git fetch origin
git rebase origin/main

# Resolve any conflicts, then continue
git rebase --continue

# Push (force-with-lease is mandatory because history has changed)
git push --force-with-lease

# Now open your PR
</code></pre>
<p>This keeps our git history clean and linear. Never merge <code>main</code> into your feature branch.</p>
<h2>Priorities</h2>
<p>We use three priority levels on issues:</p>
<p><strong>Top priority</strong> -- These must be completed within the current iteration, no matter what. If you see that you are not going to finish a top priority issue on time, signal it to the team immediately.</p>
<p><strong>Standard</strong> -- The default. Most issues fall here. They are expected to be completed within the iteration they are assigned to, but top priority issues always come first.</p>
<p><strong>Overflow hidden</strong> -- Nice to have. If the iteration turns out to be overly ambitious, these are the ones we leave for next time. Do not spend time on an overflow hidden issue if any standard or top priority issue assigned to you is still open.</p>
<p>You know you are treating something as a priority when, for any given span of time, you are deploying significantly more effort on it than on anything else. Check daily if your efforts match your priorities.</p>
<h2>Effort Estimation</h2>
<p>Every issue must have an effort estimation label. We use t-shirt sizes:</p>

Label | Meaning
-- | --
effort-xs | Faster to fix than to create the issue
effort-s | Thought needed but no apparent difficulty
effort-m | Potential extra steps, but several easy things to do
effort-l | Research and thought needed to achieve
effort-xl | Has to be split in several sub-issues


<p>If you think an issue is underestimated, you are probably right -- change the label.</p>
<p><code>effort-xl</code> issues must be broken down into smaller sub-issues before they can be assigned to anyone. Within an iteration, avoid taking on more than one <code>effort-l</code> alongside your other issues.</p>
<h2>Naming Conventions</h2>
<p>Consistency in naming makes everything easier to navigate. Follow these conventions strictly.</p>
<p><strong>Branches</strong></p>
<pre><code>&lt;issueId&gt;-&lt;type&gt;&lt;scope&gt;-&lt;name&gt;
</code></pre>
<p>Example: <code>35-featplunger-launch-the-ball</code></p>
<p><strong>Commits</strong></p>
<pre><code>&lt;type&gt;/&lt;scope&gt;: &lt;description&gt;
</code></pre>
<p>Example: <code>feat/plunger: launch the ball</code></p>
<p><strong>Pull Requests</strong></p>
<p>PR titles must match the branch name.</p>
<p><strong>Common types:</strong> <code>feat</code>, <code>fix</code>, <code>refactor</code>, <code>docs</code>, <code>test</code>, <code>chore</code>.</p></body></html>
