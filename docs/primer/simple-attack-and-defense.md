# How a secret key leaks from a chip, and one simple way to stop it

This is a plain-language walk through a real result: reading an AES secret key out of a chip by
watching its electricity, then blocking that same attack with a small trick called masking. You
do not need any background to follow it.

## The idea in one line

When a chip encrypts something, the amount of power it draws shifts depending on the data it is
working on. Watch that power closely and you can work backwards to the secret key. You never
have to break the math.

## The one moment that matters

AES does a lot of steps. The attack only cares about one of them. Early on, the chip takes a
byte of your message, mixes it with a byte of the secret key, and pushes the result through a
fixed scramble table called the S-box. Out comes a value, and the chip's power at that instant
depends on it.

![The leaky moment](img/fig1_leak.png)

That is the whole foothold. Recover that value from the power and you have recovered the key
byte that made it.

## A tiny example

Say one key byte is `0x2B` and the matching message byte is `0x6A`.

- Mix them: `0x6A XOR 0x2B = 0x41`.
- Scramble: the S-box turns `0x41` into `0x83`, which is `1000 0011` in bits.
- That value has three 1s, and the chip burns slightly more power when there are more 1s.

We do not know the key, so we just try all 256 possible values for that one byte. For each guess
we predict what the power should look like, then see which guess matches the real power. Only the
right one fits. Do that for all 16 key bytes and the whole key falls out.

## The hack

In practice this is statistics over a pile of measurements. The correct guess produces a
prediction that moves with the measured power. The other 255 guesses look like noise. Plot them
all and the right key byte pokes up above the rest.

![One guess stands out](img/fig2_attack.png)

On a real board, this pulled out the entire key from about a hundred measurements. A
neural-network version of the same trick did it in roughly a dozen.

## The fix: masking

The attack works because that secret value sits in the chip the same way every time, in plain
view of anyone watching the power. Masking takes that away. Before the chip ever touches the
value, it hides it behind a fresh random number, a new one for every single encryption.

![Masking hides the value](img/fig3_masking.png)

Look at what changes. The real secret is identical each run, but the number the chip actually
handles is different every time because of the random mask. To someone watching the power, it is
just noise. And here is the neat part: the random number cancels itself out at the end, so the
encryption still spits out the correct answer. You get the protection for free.

## Did it work?

It did. With masking switched on, the same two attacks ran again on the same chip. Neither could
find the key, even after thousands of measurements, far past what it took to crack the
unprotected chip.

![Before and after](img/fig4_result.png)

## The honest bottom line

A running chip quietly leaks hints about its secrets through its power, and that is enough to
lift an encryption key with surprisingly little work. Masking shuts that down by randomizing the
data the chip handles, and it stopped both attacks here. One caveat worth saying out loud: this
covers the simple, single-point attacks shown above. A determined attacker can push further,
which is why real devices stack several defenses on top of each other. As a first line, though,
masking turns an easy break into a hard one.
