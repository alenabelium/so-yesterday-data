---
video_id: LqgvLRF5O4k
template_id: tutorial
template_version: 1
source_summary: ../summaries/2026-12-04-you-need-to-start-using-claude-code-like-this.md
source_transcript: ../transcripts/2026-12-04-you-need-to-start-using-claude-code-like-this.md
source_summary_hash: sha256:14161b51015abee05b25b088714f217b4a023dedd5cbc1e5881022e27877153b
source_transcript_hash: sha256:c6e091d4879bcf4edfcd8a754be3b01dbbcd053998fd7aa52fa586b88219d0c6
fill_id: e5c95e98-2252-4eef-8ff6-9eec28b6b037
published_at: '2026-12-04T18:16:22.559886'
key_points_suppressed: true
provenance: agent:template-fill-v1
---

## Headline takeaway

By the end of this video, you'll have a production-ready workflow for building and deploying full-stack apps with AI agents, using Git, GitHub, and automated checks.

## Prerequisites

### GitHub account
- **Kind**: account
- **Note**: Free account needed to host repositories, manage issues, and review pull requests.

### Vercel account
- **Kind**: account
- **Note**: Free tier available; used for deploying the app to production.

### Google Cloud Platform account
- **Kind**: account
- **Note**: Required for setting up Google login OAuth credentials.

### Node.js and npm
- **Kind**: tool
- **Note**: Needed for running the app locally and using CLI tools like Vercel CLI.

### Git
- **Kind**: tool
- **Note**: Version control system; can be installed by the coding agent if not present.

### Claude Code
- **Kind**: tool
- **Note**: The AI coding agent used throughout the tutorial.

### Basic understanding of web development
- **Kind**: knowledge
- **Note**: Familiarity with HTML, CSS, and JavaScript is helpful but not required.

## Steps

### Set up the project folder and initial HTML page
- **Timestamp**: [03:50](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=230)
- **Action**: Create a new empty folder for the project and ask the coding agent to create a simple HTML page with the text 'Hello Mon' to set up the environment.
- **Command Or Clicks**: Open a new folder named 'Secret Santa' and ask: 'Please create a simple HTML page with the text Hello Mon.'

### Initialize Git repository and create first commit
- **Timestamp**: [04:57](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=297)
- **Action**: Ask the agent to initialize a Git repository and create the first commit to start tracking changes.
- **Command Or Clicks**: Ask: 'Please initialize the Git repository and create our first commit.'

### Make a change and revert it
- **Timestamp**: [05:40](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=340)
- **Action**: Request a change to the page text, then revert it to demonstrate Git's ability to undo changes.
- **Command Or Clicks**: Ask: 'Please change the text on the page to hello dad.' Then ask to revert the last change.

### Push code to GitHub
- **Timestamp**: [07:02](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=422)
- **Action**: Create a GitHub account, install GitHub CLI, and push the project to a new repository.
- **Command Or Clicks**: Go to github.com, register, then ask: 'Please set up GitHub CLI on my computer.' Then: 'Please upload this project to GitHub as a new repository, for example Secret Santa Tutorial.'
- **Choice Branch**: Choose repository visibility: public or private.

### Deploy to Vercel
- **Timestamp**: [10:30](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=630)
- **Action**: Sign up for Vercel, connect GitHub, and deploy the project to get a live URL.
- **Command Or Clicks**: Go to vercel.com, sign up, click 'Create New Project', connect GitHub, import the repository, and click 'Deploy'.

### Create a GitHub issue and fix it directly
- **Timestamp**: [12:27](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=747)
- **Action**: Create a GitHub issue for centering the text, then ask the agent to fix it and push directly to master to show the risk.
- **Command Or Clicks**: Create issue 'Center text' on GitHub. Then ask: 'Please fix ticket number one.'

### Use feature branch and pull request
- **Timestamp**: [14:18](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=858)
- **Action**: Create a new issue for changing the font, then instruct the agent to fix it on a feature branch and create a pull request.
- **Command Or Clicks**: Create issue 'Change font to Poppins'. Then ask: 'Please fix task number two. You should use a feature branch and create a merge request when finished.'

### Review and merge the pull request
- **Timestamp**: [16:14](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=974)
- **Action**: Review the pull request, check the files changed and CI checks, then merge it into master.
- **Command Or Clicks**: On GitHub, open the pull request, click 'Merge pull request', then 'Confirm merge'.

### Create memory files agents.md and vision.md
- **Timestamp**: [19:12](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1152)
- **Action**: Ask the agent to create agents.md and vision.md to enforce workflow rules and project vision.
- **Command Or Clicks**: Ask: 'Please create two files in the root of this project: agents.md and vision.md.'

### Add rules to agents.md
- **Timestamp**: [20:20](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1220)
- **Action**: Instruct the agent to add rules requiring issues, feature branches, and pull requests for all changes.
- **Command Or Clicks**: Add to agents.md: 'All changes require creating an issue on GitHub. All changes should be made to the working branch, followed by a merge request when complete. Never commit directly to main or master.'

### Create the full-stack app with start an app skill
- **Timestamp**: [23:45](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1425)
- **Action**: Install the 'start an app' skill and use it to generate the full application, including legal pages and cookie banners.
- **Command Or Clicks**: Ask: 'Please install the skill start an app' and provide the repository URL. Then type '/start an app'.
- **Choice Branch**: Choose to install globally or per project.

### Configure Vercel CLI and environment variables
- **Timestamp**: [25:48](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1548)
- **Action**: Ask the agent to install and configure Vercel CLI to manage environment variables and project dependencies.
- **Command Or Clicks**: Ask: 'Please install and configure Vercel CLI.' Then: 'Please use Vercel CLI to configure all project dependencies for development, preview, and production. Manage environment variables on my behalf.'

### Set up Google login
- **Timestamp**: [30:01](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1801)
- **Action**: Create a Google Cloud project, configure OAuth consent screen, and create OAuth client credentials.
- **Command Or Clicks**: Go to cloud.google.com, create a project, configure OAuth consent screen, add authorized redirect URIs, and create a web application client.
- **Choice Branch**: If using email/password, skip this step.

### Add automated tests and CI checks
- **Timestamp**: [34:14](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2054)
- **Action**: Ask the agent to add unit and end-to-end tests, and set up CI checks on GitHub.
- **Command Or Clicks**: Ask: 'Add a set of tests for unit and end-to-end testing. Keep tests compact and minimal. Add the test suite to GitHub, as well as CI checks.'

### Review the pull request with tests and screenshots
- **Timestamp**: [36:12](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2172)
- **Action**: Review the pull request, check the CI checks and screenshots, then merge it.
- **Command Or Clicks**: On GitHub, open the pull request, verify checks passed, click 'Merge pull request'.

### Create a design system
- **Timestamp**: [39:39](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2379)
- **Action**: Find a design reference on Dribbble, create a design.md file, and update the app to use it.
- **Command Or Clicks**: Go to dribbble.com, copy a design image, then ask: 'Create a design system from the attached image.' Then: 'Create a design.md file in the root of this project, filling it in according to the attached template. Add this rule to agents.md:

### Install and run app review skill
- **Timestamp**: [42:09](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2529)
- **Action**: Install the app review skill and run a security audit to generate GitHub issues.
- **Command Or Clicks**: Ask: 'Please install the app verification skill.' Then: 'Only do a security audit and create GitHub issues.'

### Set up software factory with Coden
- **Timestamp**: [44:12](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2652)
- **Action**: Install Coden, open the project, and configure the software factory mode with a daily budget and agent count.
- **Command Or Clicks**: Go to codin.app, install, open the project, switch mode to 'software factory', set daily budget to $20, choose 6 agents, and enable auto-merge if desired.
- **Choice Branch**: Choose software factory or dark factory mode.

### Assign tasks to the factory
- **Timestamp**: [46:27](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2787)
- **Action**: Create GitHub issues and assign the 'coden-factory' label to let the factory process them.
- **Command Or Clicks**: Create issues on GitHub and add the label 'coden-factory'.

## Gotchas

### Don't push changes directly to master; always use feature branches and pull requests to avoid breaking production.
- **Severity**: blocking
- **Timestamp**: [13:23](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=803)

### Avoid using SQLite for production apps; it won't deploy to hosting services like Vercel.
- **Severity**: blocking
- **Timestamp**: [23:45](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1425)

### Don't let the agent create a huge test suite; keep tests minimal to avoid slow CI runs.
- **Severity**: heads_up
- **Timestamp**: [34:14](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2054)

### You must provide a privacy policy URL to publish your Google OAuth app.
- **Severity**: serious
- **Timestamp**: [31:02](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=1862)

### CI checks can take 15-20 minutes; be patient or narrow the tests.
- **Severity**: heads_up
- **Timestamp**: [36:12](https://www.youtube.com/watch?v=LqgvLRF5O4k&t=2172)

## Where to go next

Now that you have a production-ready workflow, explore scaling it with software factories and dark factories. Check out the linked resources for design systems and more advanced agent programming tutorials.

## Concepts surfaced

[[git-workflow]] · [[github-issues]] · [[pull-requests]] · [[feature-branches]] · [[ci-cd]] · [[software-factory]]
