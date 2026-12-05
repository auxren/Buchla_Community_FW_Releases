# Fixed bugs — 272e 31.0C3 (relative to Buchla 31.0b1; items 1 to 7 are carried over from 31.0C1, items 8 to 10 are new in 31.0C2, item 11 is new in 31.0C3)

## 1. Display and LEDs freeze for about 2 seconds after turning a tuner knob quickly
**Symptom.** Turning a tuner's encoder several notches quickly froze every display and LED for roughly 1.6–2.2 s
(it scaled with the number of notches), and then everything caught up.
**Cause.** Each encoder notch queued a panel event, and the module drained the whole queue before refreshing the panel.
Every event retuned the FM tuner chip, which takes about 60 ms, so 30 notches meant about 2 s with no refresh.
**Fix.** While more panel events are waiting, the retune is deferred. When the queue is empty the module retunes once,
to the final frequency of each tuner. Nothing is retuned twice, and the radio always ends on the frequency shown.

## 2. Lag after pressing Remote or other panel controls
**Symptom.** The Remote LED, and other panel actions, followed the button press after a noticeable delay.
**Cause.** Every panel action sends a notification over the 200e bus, and the module waited for that transmission to finish
before carrying on.
**Fix.** The panel no longer waits for the bus message to complete.

## 3. Permanent lock-up if the 200e bus is slow, busy or stuck
**Symptom.** With a slow bus, a missing acknowledge or a bus held low, the module stopped responding until power-cycled.
**Cause.** The module waited for the bus at three points with no time limit.
**Fix.** Each of the three waits now gives up after about 10 ms and the module recovers, using Buchla's own abort routine
for a failed transmission.

## 4. A stray key code 23 halted the module
**Symptom.** Occasionally the module stopped responding permanently; only a power cycle recovered it.
**Cause.** Key code 23 from the panel scanner was handled as an endless loop.
**Fix.** Key code 23 is now ignored.

## 5. A stuck panel-encoder line could freeze the whole module
**Symptom.** If the panel encoder line stayed active, the module stopped doing anything else.
**Cause.** The panel interrupt waited for the encoder line to be released with no time limit, with other work blocked meanwhile.
**Fix.** The wait is limited to about 0.5 ms. If the line is still stuck, the panel interrupt is switched off and the module keeps
running, and it is switched on again automatically as soon as the line is idle.

## 6. A burst of panel events could wipe the whole event queue
**Symptom.** After a very fast burst of controls, the panel could ignore everything that had been queued.
**Cause.** The 128-byte panel event queue had no check for being full, so new events could overwrite unread ones and make the
queue look empty.
**Fix.** When the queue is full, new events are dropped instead (capacity 127 events); queued events are never lost.

## 7. Card BACKUP and RESTORE could hang the module
**Symptom.** A BACKUP or RESTORE with a wedged bus froze the module permanently.
**Cause.** Four places in the card routines waited for the bus to become idle with no time limit.
**Fix.** Each of the four waits now gives up after about 80 ms and the transfer continues, so a failure is reported through the
routine's normal status handling instead of freezing the module.

## 8. After a collision on the bus the module could stop answering (new in 31.0C2)
**Symptom.** After a bus message was cut short (a collision with another device sending at the same moment, a bus error, a stop or repeated start in mid-message), the module could become "deaf but sending": its panel stayed alive and it still sent messages, but it no longer answered queries from the bus.
**Cause.** The module keeps incoming bytes in a receive buffer. A message cut short left its first bytes behind, and the module then read the next message starting from the wrong place, so every later message was misread.
**Fix.** The start of every incoming message is remembered. If a message is cut short, its bytes are taken back out of the buffer, so the next complete message (for example a query) is read normally. A message that is cut short is lost, but nothing after it is.

## 9. A bus send that timed out could still fire later (new in 31.0C2)
**Symptom.** After a send gave up waiting for the bus, its start could still go out at the end of another device's message and disturb it.
**Cause.** The timeout handler tried to cancel the pending start, but did so on the wrong register page, so the cancel had no effect.
**Fix.** The cancel is now done on the correct page, so a timed-out send really stops.

## 10. More waits with no time limit are now limited (new in 31.0C2)
**Symptom.** The module could still freeze if one of these never finished: a Save, Copy or Exchange command waiting for a busy bus; the card BACKUP/RESTORE transfer waiting for the bus; the radio chip never signalling the end of a tune or a seek.
**Cause.** Each of those waits had no time limit.
**Fix.** Each one now gives up after a limit and carries on through the module's normal error or finish path. The bus waits give up after a few seconds at most (the main loop gets only a small share of the processor time); the card transfer waits after about a quarter of a second; a tune after a few seconds and a seek after a couple of minutes, far longer than any normal tune (about 60 ms) or full-band seek takes. The limits were worked out from the code and the clock setup, not measured on a module.

## 11. Bus Copy and Exchange commands were not range-checked (new in 31.0C3)
**Symptom.** A damaged or misread bus frame read as a Copy (0x07) or Exchange (0x08) preset command could make the module write over flash outside its preset bank, or loop forever erasing and rewriting the preset pages until power-off (a hung module and scrambled presets).
**Cause.** Buchla's firmware reads the first, last and destination slot numbers from the frame and never checks that they lie within the 30 preset slots.
**Fix.** The two commands are checked before anything is done. If the last slot is above 29, the first slot is after the last, or the destination range would run past slot 29, the frame is ignored: no flash write, and the module takes its next frame. Commands inside the bank are unchanged.

## Version
The module reports **31.0C3** (key code 22 and the module announcement on the bus).
