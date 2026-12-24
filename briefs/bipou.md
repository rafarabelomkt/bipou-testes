# Brief: Bipou, the delivery driver's helper

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the context changes.

Bipou is a web app (PWA) in Brazilian Portuguese for Mercado Livre package
drivers in Porto Nacional, Tocantins. Many users are older people with little
experience with phones. Use it the way your persona would, to reach your
persona's `goal` (personas.json).

- On the first screen, choose "Continuar sem entrar" (do not create an account
  and do not sign in with Google). Then fill the welcome screen with a made-up
  name and press "Começar".
- The camera barcode reader cannot work here. To count packages, type the codes
  by hand: a package code has exactly 11 digits (for example 45123456789,
  45123456790, 45123456791). Codes with another length are refused on purpose.
- Watch closely for what matters to these users: text that is cut or wraps one
  word alone on a line, numbers that overflow their box, buttons too small or
  too close to tap, words a simple driver would not understand, steps with no
  way back, and anything that loses data.
- Write report.md and the issue titles in Brazilian Portuguese, simple words.
