# PR #915 · Cross-browser wheel input

Tested locally on Linux with Node 26.15.1 and Playwright 1.65.1. The baseline is [Kowshi1101’s candidate](https://github.com/Kowshi1101/aiconnect/commit/89471d5e30ceec811ef72aeb5262f276f164e914). The original Firefox patch also passes git apply --check on GitHub’s merge tree 26c6543. The original PR head alone predates wheelOverChat.

## Evidence

The original Firefox run passed both positive controls and failed all four containment cases. In the long conversation, the event reached the intended element at scrollTop 0 with computed overscroll-behavior-y set to contain. The outer page moved from 453 to 153.

A separate page had a 200px fixed scroller, 800px of content, and the document at scrollY 700. These are final document positions after one upward wheel input.

| Input | auto | contain | none |
| --- | ---: | ---: | ---: |
| Chromium Playwright | 400 | 700 | 700 |
| WebKit Playwright | 400 | 700 | 700 |
| Firefox Playwright headless | 400 | 400 | 400 |
| Firefox Playwright headed | 400 | 400 | 400 |
| Firefox X11 headed | 562 | 700 | 700 |

One X11 notch and a Playwright delta of -300 differ in magnitude. The comparison checks whether the parent moves. The result isolates the behavior to the input path in this setup. It does not establish a browser-wide defect.

## Candidate and trade-offs

The patch changes only the test and CI workflow. A dedicated Linux Xvfb display and xdotool drive Firefox for this file. An event check verifies that the intended element actually received a trusted upward wheel event. The original page position checks remain. No new skips or retries. The other engines retain Playwright input.

Keep this file serial on its own display. Do not set AIC_XVFB_WHEEL on a personal desktop. The approach adds Linux dependencies and uses Firefox-specific coordinates. Local headless Firefox without the flag still exhibits the original failures.

## Reproduction on a fresh Ubuntu checkout

Use Node 26. Place the patch outside the checkout. Run from the repository root at 89471d5.

    npm ci --ignore-scripts
    npx playwright install --with-deps firefox chromium webkit
    npm run build -w packages
    npm run e2e -w @tensorpass/demo -- wheelOverChat --project=firefox --workers=1

After the baseline, apply the patch and run the same six cases.

    git apply ../firefox-wheel.patch
    sudo apt-get install -y xdotool xvfb xauth
    AIC_XVFB_WHEEL=1 xvfb-run -a -s "-screen 0 1600x1000x24" npm run e2e -w @tensorpass/demo -- wheelOverChat --project=firefox --workers=1
    npm run e2e -w @tensorpass/demo -- wheelOverChat --project=webkit --project=chromium
    npx tsc -p apps/demo
    npx eslint apps/demo/e2e/wheelOverChat.e2e.ts

The local harness reused a Vite server on port 4615 with separate trace directories. These results cover only the local wheel suite. No changes to paste or interrupted-order tests.

## Local verification

Firefox passed 6/6 with native input and 6/6 on the repeat under xvfb-run. Chromium and WebKit each passed 12/12 across two repetitions of the six scenarios. The reported WebKit failure did not reproduce. TypeScript and ESLint passed.

## WebKit follow-up

In [the first Linux CI run](https://github.com/tgevorgyan3/aiconnect/actions/runs/51850509563), Firefox and Chromium passed all six cases each. WebKit passed five. With an empty inline conversation the document stayed at scrollY 453 for the entire five-second assertion window. The unchanged case passed five consecutive local runs, so the cause remains uncertain.

Waiting for paint in [headless WebKit](https://github.com/tgevorgyan3/aiconnect/actions/runs/51851833543) and switching to [headed WebKit GTK](https://github.com/tgevorgyan3/aiconnect/actions/runs/51852095092) both produced the same failure. The patch drops the extra frame wait.

[Event diagnostics](https://github.com/tgevorgyan3/aiconnect/actions/runs/51852436672) confirmed WebKit delivered a trusted upward wheel event to the log even when the page stayed at 453. Chromium failed four extra event checks, so its original Playwright input and scroll checks are retained without using the passive listener as a delivery oracle.

[Targeting the log padding](https://github.com/tgevorgyan3/aiconnect/actions/runs/51852674039) also left the page at 453. The original hover location is restored.

For WebKit pages starting at the top, the current experiment scrolls down in the page margin with a wheel input and verifies the document reaches the bottom before hovering. It then sends the original single upward input. This separates setup failures from failures over chat. Firefox and WebKit also check trusted upward event delivery. The fork runs WebKit headed under Xvfb.
