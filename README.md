# Caesar-Vigenere-demo

The substitution ciphers that taught the world to think about keys —
and the frequency-analysis attacks that ended their usefulness. One
self-contained HTML file with no build step, no dependencies, and no
server.

Open `index.html` in any modern browser, encrypt with Caesar or
Vigenère, then watch a browser-side attacker break either cipher in
milliseconds using nothing but the statistics of English.

- **Live (GitHub Pages):** <https://harpoonsecurity.github.io/Caesar-Vigenere-demo/>
- **Live (mirror):** <https://theqissilent.app/apps/caesar-vigenere.html>

## What it shows

### Caesar cipher (interactive)
- Type any plaintext, slide the shift `k` from 0 to 25, watch the
  ciphertext update in real time.
- Visual cipher wheel: the alphabet on top, the shifted alphabet
  beneath, with each letter mapping clearly visible.
- Encrypt and decrypt buttons demonstrate the symmetric inversion.

### Breaking Caesar — frequency analysis
- Paste any Caesar ciphertext; the attacker computes letter
  frequencies, ranks all 26 candidate shifts by chi-squared
  distance from the English distribution, and displays the
  winner highlighted at the top.
- Live histogram comparing observed frequencies to the expected
  English distribution.

### Vigenère cipher (interactive)
- Type plaintext + key; see plaintext, key (cycled), and
  ciphertext aligned letter-by-letter so you can read off
  exactly which key letter shifts which plaintext letter.

### Breaking Vigenère — Kasiski + IoC + frequency
- Paste any Vigenère ciphertext; the attacker:
  1. Computes the Index of Coincidence for each candidate key
     length (1–12). The right key length stands out — its
     streams have IoC ~0.067 (English-like) while wrong
     lengths give ~0.038 (random-like).
  2. Splits the ciphertext into streams at the chosen key
     length and runs Caesar frequency-analysis on each stream.
  3. Combines the recovered shifts into the keyword.
  4. Decrypts the ciphertext with the recovered key.
- Shows the IoC table with the chosen key length highlighted.

### Why this still matters
- The plaintext-key separation that Caesar pioneered is now
  Kerckhoffs's principle.
- Vigenère's polyalphabetic idea matures into modern stream
  ciphers (ChaCha20, AES-CTR), with key material that's
  computationally indistinguishable from random.
- The exact failure mode that breaks Caesar and Vigenère —
  ciphertext leaking the statistical structure of the underlying
  language — is what every modern cipher is engineered to avoid.

## Implementation notes

Everything is in one file (`index.html`) — HTML, CSS, and a
from-scratch JavaScript implementation including:

- Caesar shift (preserves case, ignores non-letters).
- Vigenère encrypt/decrypt with key normalization.
- Letter frequency analysis and chi-squared scoring against
  Norvig's English letter frequencies.
- Index of Coincidence calculation.
- Smallest-key-length selection (smallest n with avg IoC > 0.058)
  to avoid latching onto multiples of the true key length.
- Per-stream Caesar break to recover each position of a
  Vigenère keyword.

Verified against:

- Caesar round-trip (encrypt + decrypt restores plaintext).
- Caesar break recovers k=3 on the Pride and Prejudice opening.
- Vigenère round-trip with key `LEMON`.
- Vigenère break recovers `LEMON` and full plaintext from a
  single 100-character ciphertext (IoC at n=5: 0.059, well
  above the random baseline).

## Part of

This is one app in a small, growing collection of cryptography
demonstrations at <https://theqissilent.app/>.

## License

The MIT License (MIT)

Copyright (c) 2026 Jim Walker (<https://www.linkedin.com/in/jimwalker80/>)
