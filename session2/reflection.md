**Q1: How do Issues and pull requests together support change control?**
An Issue explains what needs to change and why. A pull request holds the code that makes the change and links back to that Issue. The team reviews and approves the change before it's merged, so every change can be traced.

**Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?**
It happened because two branches changed the same lines in the same file. Git couldn't decide which version to keep. Teams can avoid this by pulling from main often, keeping branches small, and not editing the same file at the same time.

**Q3: What would be lost if people merged straight into main without a pull request?**
No one would review the code first, so mistakes could go straight into main. There would be no record of who approved each change or why. Changes would also be harder to trace back to their Issues.