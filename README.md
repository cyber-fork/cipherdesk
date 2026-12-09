# Cipherdesk

Chain encodings and classic ciphers in your browser, and see the output of every step.

**Live demo:** https://cyber-fork.github.io/cipherdesk/

Paste some text, stack steps like *Base64 decode → hex decode → ROT13*, and watch where a puzzle turns into something readable. Useful for CTF challenges, reading encoded data in logs and network captures, and learning how common encodings work.

Everything runs locally in your browser. No libraries, no network requests, nothing is uploaded.

## Features

- **24 operations** across encodings and classic ciphers (table below)
- **Step-by-step output:** each step shows its own result, so you can see exactly where a chain breaks
- **Clear errors:** a failing step turns red with a plain explanation, and later steps are skipped
- **Guess the encoding:** automatically peels off up to six layers of common encodings
- **Example menu:** nine ready-made puzzles to learn from
- **Copy result** button, light and dark themes, keyboard-friendly controls

## Operations

| Group | Operations |
|---|---|
| Base encodings | Base64 encode/decode, Base32 encode/decode |
| Byte encodings | Hex encode/decode, Binary encode/decode, Decimal ASCII encode/decode |
| Web | URL encode/decode, HTML entity encode/decode |
| Classic ciphers | ROT13, ROT47, Caesar shift (adjustable), Atbash, Vigenère encrypt/decrypt (keyed) |
| Other | Morse encode/decode, Reverse, Remove whitespace |

## Examples to try

Choose these from the **Try an example** menu, or paste them yourself.

| Input | Steps that solve it | Result |
|---|---|---|
| `NmQ2NTY1NzQyMDYxNzQyMDc0Njg2NTIwNmM2MTYy` | Base64 decode → Hex decode (or press **Guess**) | `meet at the lab` |
| `... -.-. .- -. / - .... .` | Morse decode | `SCAN THE` |
| `gur jro freire vf ba cbeg rvtugl` | ROT13 | `the web server is on port eighty` |
| `dwwdfn dw gdzq` | Caesar shift, amount 23 | `attack at dawn` |
| `lxfopvefrnhr` | Vigenère decrypt, key `LEMON` | `attackatdawn` |
| `MZXW6YTBOI======` | Base32 decode | `foobar` |
| `107 97 108 105` | Decimal ASCII decode | `kali` |

## How it works

Each operation is a small pure function: text in, text out. A pipeline is just a list of steps, and the tool feeds the output of one step into the next. If a step throws, that step is marked as failed and the remaining steps are skipped instead of showing misleading output.

**Guess the encoding** tries a set of detectors on the current text, in order: binary, Morse, hex, URL encoding, HTML entities, Base32, then Base64. A detector only counts if the pattern matches **and** the decoded result looks like real text (mostly printable characters, mostly letters, digits and spaces). That second check matters. For example, the word `PASSWORD` is valid Base32 and decodes to a handful of symbols, so it must be rejected, not reported as a hit. The guesser then repeats on the decoded text to find nested layers.

The guesser does not try ciphers such as Caesar or Vigenère. Those need a key or a human judgement call about what looks right.

## Run it locally

No build step. Download `index.html` and open it in a browser.

## Add your own operation

Operations live in one object in `index.html`. Add an entry:

```js
upper: {
  label: "Uppercase",
  run: function (s) { return s.toUpperCase(); }
}
```

- Add `err: "message"` to explain failures (the function should `throw` on bad input).
- Add `param: 3` for a number input, or `param: "KEY", ptype: "text"` for a text input. The value is passed to `run` as the second argument.
- It then appears in every step's dropdown automatically.

## Limitations

- Encoding is **not** encryption. Base64, hex and Morse hide nothing, and Caesar, ROT13, Atbash and Vigenère are trivially broken. Use this tool for puzzles and reading data, never to protect secrets.
- Text is handled as UTF-8. Decoding bytes that are not valid UTF-8 (for example, a Base64-encoded image) reports an error instead of showing binary data.
- The guesser can occasionally suggest a layer that is not really there. Check each step.

## Ideas for future work

- More operations: Base58, ROT-N brute force viewer, XOR with a key, A1Z26
- Shareable links that store the input and steps in the URL
- Save and load named pipelines
- Frequency analysis to help crack Caesar and substitution ciphers
