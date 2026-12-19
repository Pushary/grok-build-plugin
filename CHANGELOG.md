# Changelog

## 0.1.10

- `pushary` skill 0.14.5, from 0.14.4: the night rule for taking the safe default now says it also needs no reply with `handoffAction: "stop"`, matching the guidance Pushary sends with `personNight`.

## 0.1.9

- `pushary` skill 0.14.4, from 0.14.3: when the agent takes the safe default during the person's night, it first closes the question with `cancel_question`, so the question no longer waits for them in the morning. A reply with `handoffAction: "stop"` means stop. If `cancelledByThisCall` is not true it waits once with `wait_for_answer` and follows the answer, and a question still pending means no default.

## 0.1.8

- `pushary` skill 0.14.3, from 0.14.2: when an `ask_user` reply or a `schedule_reminder` result carries `personNight`, it is night for the person and they are likely asleep. The agent does not try to wake them: it works on something else, takes the safe default and lists it, or stops with a short note, and tells them when their night ends.

## 0.1.7

- `pushary` skill 0.14.2, from 0.14.1: `ask_user` takes PDFs, recordings and a video uploaded with `prepare_attachment`, and links written as https URLs or [label](https://...) open when tapped.

## 0.1.6

- The plugin description says that if you miss the push, Pushary can call you and take your answer by voice. No skill or connector changes.

## 0.1.5

- `pushary` skill 0.14.1, from 0.14.0: the Mac branch points to Branch 4 for the command line, which Branch 3 became when the Windows app branch was added.

## 0.1.4

- `pushary` skill 0.14.0, from 0.13.7: offers the Pushary Windows app on Windows, sends clients with no shell to their connector, offers setup once when Pushary is missing, and lists the current plans.

## 0.1.3

- `pushary` skill 0.13.7, from 0.13.6: every Pushary command it gives is written `npx -y pushary@latest …`, and `npx.cmd -y pushary@latest …` in PowerShell, so npm installs the CLI without stopping to ask "Ok to proceed? (y)".

## 0.1.2

- `pushary` skill 0.13.6, from 0.13.5: a risky step, such as a recursive delete, a force-push or a deploy, is no longer described as deny-only on the phone. The Pushary app approves one from 1.0.66 after Face ID or the phone's passcode. The lock screen, an older app and a workspace that requires the keyboard for risky steps still offer only deny and `defer` ("Handle on your machine"). What an agent passes and how it reads `defer` are unchanged.

## 0.1.1

- `pushary` skill 0.13.5, from 0.13.4: on a `select` question, agents pass `allowOther: true` unless their options cover every answer, so you can type your own reply instead of picking the closest option. The Other box shows on the pushary.com decision page and in the Android app from 1.0.64; the iOS app gets it with 1.0.65. Other places you answer show the options as before.

## 0.1.0

- First release. Grok Build connects to Pushary's hosted MCP server with a Pushary sign-in, and the bundled `pushary` skill tells it when to ask you a question on your phone and when to send a push.
