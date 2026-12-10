# An email carries its thread, and an inbound email its reply headers

> The user's decision, 2026-12-09, from Iron Rainbow's issue #2675. Since v0.3.0. Changes in part [An email has an unsubscribe URL](2026-10-26-an-email-has-an-unsubscribe-url.md) (one more header groundwork-email writes itself) and [Inbound mail goes to one function of the app](2026-10-26-inbound-mail-goes-to-one-function-of-the-app.md) (three more keys of the inbound email).

**What was wrong:** an app could not tell a reply from a new mail. `normalize-inbound-email` kept Postmark's `MessageID` (Postmark's own id, not the mail's `Message-ID` header) and dropped Postmark's `Headers`, so `In-Reply-To` and `References` never reached the app. Iron Rainbow put every mail from one sender on that sender's open inquiry: a partner's second, unrelated request landed on the first. And an app's answer could not say what it answers, so it sat outside the reader's conversation.

**Decision:**

1. An inbound email has three more keys, read from Postmark's `Headers` (the header's name in any case):

   ```clojure
   {:message-id     "…"                      ; still Postmark's: the key a redelivery is told apart by
    :rfc-message-id "<a2@example.com>"       ; the mail's own Message-ID, nil when missing
    :in-reply-to    "<q7@mtasv.net>"         ; the Message-ID it answers, nil for none
    :references     ["<a1@…>" "<q7@…>"]      ; its thread, oldest first, [] for none
    …}
   ```

   Each is the `<id@domain>` found in the header, as written; folding, comments and anything else are left out.

2. An email has `:thread`, required: the Message-IDs of the mails it answers, oldest first, 1 to 50, or nil. For a thread, groundwork-email writes RFC 5322's two reply headers itself:

   ```
   In-Reply-To: <the last>
   References: <the first> … <the last>
   ```

   ```clojure
   (email/queue-email! mailer transaction
                       {…
                        :unsubscribe-url nil
                        :thread          ["<a1@partner.example>" "<pm-2@mtasv.net>"]})   ; nil for none
   ```

   A Message-ID without its angle brackets, or with a space, a comma or a quote (which would break the header), is refused, `:groundwork-email/bad-email`; `[]` too: no thread is nil. The log provider writes `:thread-length` in its place. Still no other header can be set.

**Why:** the reply headers are how every mail program threads, so they are the only signal that tells "a reply to our quote" from "a new request from the same person" without guessing by sender. Written once in the library, the pair is spelled right in every app, and the app only says which mails it answers. `:message-id` stays Postmark's id: apps dedupe redeliveries by it, and the mail's own header may be missing.

**The price:** every app's emails write `:thread nil` (Iron Rainbow's about 30). A job queued before v0.3.0 has no `:email/thread` in its params; the params' shape takes it as optional (the email's shape doesn't), so such a job is sent without the headers. A job queued by v0.3.0 carries it, and v0.2's closed params shape refuses it: don't go back to v0.2 with such jobs waiting.

**Instead of:**
- **A, `:thread` optional:** no change in apps, but it breaks this library's rule that an email writes every key out
- **B, a free `:headers` map:** turned down before: an app could send a header that breaks the mail
- **C, the app's own reply address per conversation (`shop+token@…`):** works when a mail program drops the headers, but puts a code in every address the reader sees; the user turned it down
