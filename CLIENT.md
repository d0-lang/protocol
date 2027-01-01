# Building a client

Advice on showing answers and asking the user, from building [DaDict](https://github.com/d0-lang/extension), a browser extension. What a client *must* do is in [PROTOCOL.md](PROTOCOL.md); nothing here is required, and when the two disagree, the protocol is right.

## Asking the user

- **Lock serious messages for a few seconds.** A changed key and a server without legal texts are easy to click away. DaDict keeps the button off for 5 seconds.
- **On a changed key**, show the stored `verification_urls`, so the user can check with the maintainers before accepting.
- **On a changed policy**, name the document, link it, and label `privacy_change` and `tos_change` as the server's own summary. Without one, only say that the document changed.
- **Let the user choose where sentences come from**, per server. DaDict offers all sites, all sites except the ones the user blocked (the default), and never.
- **Before opening a report page**, name the host it is on. It may be someone else's, like an issue tracker, and it learns the word.

→ [Identity change](PROTOCOL.md#identity-change), [Legal](PROTOCOL.md#legal), [Reports](PROTOCOL.md#reports-optional), [Lookup context](PROTOCOL.md#lookup-context-optional)

## Showing an answer

- **Labels** go next to the headword. One without an explanation is shown as it is.
- **`forms`** go on a line of their own under the headword, each with its labels, IPA and gloss. The first line then looks the same whichever form was clicked: the headword, its IPA, and the labels no form has. Forms with the same labels can share them.
- **Examples** go after the glosses of their sense.
- **Segments**: open on the main one, with the entries of the whole word. Keep the others in written order, for the user to pick.
- **A split of several words** (`word` on segments): show only the clicked word. When the user picks a piece without pointing at a letter, as with a gamepad, count its first letter as the clicked one. When they selected the text, show the whole split.
- **`match`**: underline or tint those parts of the sentence while the answer is open. In a split of several words, mark only the word you show.
- **`marked`**: show it where the user reads, by adding the marks to the word in the text. Not every font puts an accent over the right letter, so check before you add one. Send servers the text without the marks you added.

→ [Word lookups](PROTOCOL.md#word-lookups), [Context-match](PROTOCOL.md#context-match-match-on-entries)

## Credit

Show a server's `sources` when the user adds it, and again on its page in the settings. In an answer, name each link after its source.

→ [Sources](PROTOCOL.md#sources)
