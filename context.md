# Context Log

A short record of every prompt given to Claude while working on this project, two lines each.

## Prompt 1 — Understand the codebase
Shared the three tasks (run and understand the code, find the bug, fix the bug) and asked for a full walkthrough of the project first, since I'll be working on it in VS Code through WSL.
Claude found the code-base3.0 folder in Downloads, copied it into the WSL dsa_bonus folder, read every file and explained that it's a small C + Vulkan transformer inference engine, and listed the packages still needed to build it.

## Prompt 2 — Build it
Said the dependencies were installed and asked Claude to go ahead and build the project.
Claude checked the system first and found the Vulkan, BLIS, glslc and PyTorch packages still weren't there, so it asked for the install to be rerun and checked before building.

## Prompt 3 — Connect the GitHub repo
Gave the DSA-BONUS GitHub link and asked to hook it up so we can compare how the code changes over time.
Claude set up git in the project, linked the GitHub repo as origin, and saved the untouched original code as a baseline commit so every later fix shows up as a clear diff.

## Prompt 4 — Push to GitHub
Gave the go-ahead to push the local commits up to the DSA-BONUS repo.
Claude added this entry to the log and pushed the main branch so the baseline and the context file are on GitHub.

## Prompt 5 — PyTorch download is too slow
Mentioned that pip was taking around 9 hours to download torch and asked what to do about it.
Claude suggested the much smaller CPU-only torch build, then built and ran the C code without waiting; everything passed, but it spotted that the random number helper in inference.c breaks under -O3, so every test value is the same and the checks prove nothing.

## Prompt 6 — Hunt for more bugs before fixing
Asked Claude to keep looking for other bugs before touching any code.
Claude ran every engine test, checked all CPU and GPU kernels against independent reference code (all the math is correct), and found real problems in the tests, the build, and crash handling, like unit tests that never report failure and multi-head attention crashing at realistic sizes.

## Prompt 7 — Pushing back on the bug count
Said I don't think there are really five bugs.
Claude agreed and re-sorted the list honestly: the random number generator in inference.c is the one true code bug, the unit tests not failing properly is a real but smaller test issue, and the rest are robustness or setup problems rather than bugs.

## Prompt 8 — Fix the bug
Told Claude to go ahead and fix the random number generator bug in inference.c.
Claude switched the generator's state to an unsigned 32-bit type so the multiply wraps safely instead of overflowing, rebuilt, and confirmed the test data now actually varies and all 13 CPU vs GPU steps still pass.

## Prompt 9 — Push to GitHub failed
Let Claude know that pushing the commits to GitHub didn't work.
Claude checked the setup, found no saved GitHub login on this machine, and walked through signing in with the GitHub CLI or a personal access token so the push can go through.

## Prompt 10 — Torch download timed out
Pasted the pip error showing the 539 MB torch download timing out partway through on a slow connection.
Claude pointed out it was still pulling the full GPU build, gave the smaller CPU-only install with resume enabled, and noted torch is optional since the bug fix is already verified without it.

## Prompt 11 — How to log in to GitHub
Asked how to actually sign in to GitHub from the WSL terminal so the push works.
Claude gave step by step instructions for logging in with the GitHub CLI through the browser, plus the personal access token route as a backup.
