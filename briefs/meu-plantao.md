# Brief: Meu Plantão, the shift worker's calendar

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the context changes.

Meu Plantão is a web app (PWA) in Brazilian Portuguese for people who work in
shifts (plantão): nurses, doctors, prison and police officers, firefighters,
security guards, doormen. Many work in two or three places. Some are older, see
badly, type with one finger or write with spelling mistakes. Use it the way your
persona would, to reach your persona's `goal` (personas.json).

- There is no account and no login. Everything stays saved in the phone's browser.
- On the first screen ("Cadastre seu plantão") type the place name and the start
  date, choose whether the shifts are always at the same time or alternate day and
  night, and press "Confirmar". Then pick the drawing that looks like your schedule
  (24x72, 12x36 and others).
- Date and time fields open the phone's own picker, which this browser does not
  draw: tap the field, then type the date as `01/12/2026` or the time as `07:00`
  with scripts/web/type.py. It fills the field as the picker would. Do not report
  the missing picker as a bug.
- To move down a long screen, if `scroll down` does not move it, swipe with the
  finger from the bottom up (for example `swipe 180 520 180 160`). At the very top,
  pulling the screen down reloads the app on purpose (pull to refresh).
- A box "Instale o Meu Plantão" may appear: you cannot install here, press "Entendi".
- The bottom bar has four tabs: Ajustes, Calendário, Ganhos, Horas.
  Tap a day in the calendar to mark an extra shift, a swap, an absence or a sick note.
  Ganhos asks how you are paid (fixed salary, per shift, or both) and estimates the
  month. Horas counts the hours and the night hours (22h to 5h).
- Check the numbers with simple sums. A 24x72 (24 hours working, 72 resting) gives
  about 7 or 8 shifts a month; a 12x36 gives about 15. Report any count, hour or
  money value that does not add up, with the screenshot.
- Watch closely for what matters to these users: text that is cut or wraps one
  word alone on a line, numbers that overflow their box, buttons too small or too
  close to tap, words a simple worker would not understand, steps with no way back,
  and anything that loses data (go to another tab, or reload, and look again).
- Write report.md and the issue titles in Brazilian Portuguese, simple words.
