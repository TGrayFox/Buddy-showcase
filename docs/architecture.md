# Architecture and scope

The current MSI handoff describes HTML/CSS/JavaScript client modules calling a Node.js HTTP service. Reminder scheduling and task execution sit behind that interface, with OpenClaw used by the local scheduler integration.

The Mermaid overview in the README is conceptual. The captured synthetic client does not validate live service edges. Earlier architectural details and tests refer to the prior private review, not a clean commit representing the current MSI working tree.
