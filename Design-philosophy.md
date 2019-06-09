We, the two people behind `tbot`, want to create a crate which helps to develop
Telegram bots with Rust quickly and easily. Here's our vision of what `tbot`
should be:

- Easy-to-use: `tbot` should abstract away the underlying parts of the API,
  so users of `tbot` can focus on the logic of their bot without knowing what's
  under the hood.

- Type-safe: `tbot`'s API must be designed in such a way that prevents invalid
  type states and method arguments.
  
- Future-proof: `tbot`'s design must easily adapt for the future.

- Fast: `tbot` must be memory-efficient, provide zero-cost abstractions
  and be parallelizable as much as possible.

Given this, `tbot`'s design implements several patterns and design decisions.

# Modular design

One part of `tbot` only has one purpose. For example,
[`methods::SendChatAction`] only does what the [`sendChatAction`] can do:
sending one chat action. It won't send the chat action repeatedly, because
the purpose of the [`methods`] module is to provide plain methods.

One part of `tbot` must be usable independently from other parts. For example,
one only needs to use the [`methods`] module to call any method.

Whenever one part links to another part, the linkage must not be essential,
and the linkage provides additional abstractions. For example, [`Bot`]
implements the [`Methods`][trait.Methods] trait, which infers the bot's token
from the implementor, so one can call methods using an instance of a [`Bot`].
However, one can call methods without constructing a [`Bot`] but using
the [`methods`] module directly.

# Builder API

In many cases, there are optional arguments to methods. In these cases,
a Builder API must be provided. For example, the [`sendMessage`] methods has
several optional arguments. It's much easier to set optional arguments with
Builder API:

```rust
use tbot::{methods::SendMessage, types::ParseMode::Markdown, prelude::*};

let message = SendMessage::new(TOKEN, CHAT_ID, "`tbot` is amazing!")
    .parse_mode(Markdown)
    .into_future()
    .map_err(|err| {
        dbg!(err);
    });

tbot::run(message);
```

than if you passed everything to the constructor:

```rust
use tbot::{methods::SendMessage, types::ParseMode::Markdown, prelude::*};

let message = SendMessage::new(
    TOKEN,
    CHAT_ID,
    "`tbot` is amazing!",
    Some(Markdown),
    None,
    None,
    None,
    None,
)
.map_err(|err| {
    dbg!(err);
});

tbot::run(message);
```

# Borrowing, not owning

`tbot` must take ownership only when it is essential. For example, [`Bot`]
takes ownership of the token because it needs to put the token in an `Arc`,
and then passes it around when needed.

> As a side-note, we'd like to note that the other Telegram Bot crates
> _do_ take ownership of arguments without explanation. `telegram-bot`,
> for example, does this in [`SendMessage::reply_markup`][telegram-bot],
> and `telebot` does this in [`functions::FunctionSendMessage`][telebot].

# Types prevent invalid states

`tbot`'s types must prevent invalid states. For example, consider
the [`InlineKeyboardButton`] type. The docs list all (but one) fields
as optional but they state:

> You **must** use exactly one of the optional fields.

With a bad library, constructing such a type would look like this:

```rust
let button = InlineKeyboardButton::new("Rust good")
    .callback_data("rust_good");
```

<!-- This wasn't meant to be an insult towards `telebot` — I looked up how
`telebot` does this only after I wrote this snippet. It's sad that they actually
implemented a similar way. -->

What if one doesn't call `callback_data` or a similar method? What if one calls
`callback_data` _and_ `login_url`? Most likely, you won't even notice it before
you make a request. How would a good library solve this? One way is this:

```rust
let button = InlineKeyboardButton::new(
    "Rust good",
    InlineButtonType::Callback("rust_good"),
);
```

You can see that this way it's impossible to pass several types; if you pass
none, you get a clear compile-time error.

# Easy adaptation for the future

`tbot` must designed in such a way that makes it adaptable for the future.
For example, at the time of writing this, `async`/`await` is yet to come.
Without it, writing a simple bot with `tbot` looks like this:

```rust
let bot = tbot::bot!("BOT_TOKEN");

let me = bot
    .get_me()
    .into_future()
    .map(|me| {
        dbg!(me);
    })
    .map_err(|err| {
        dbg!(err);
    });

tokio::run(me);
```

And we expect that rewriting this snippet with `async`/`await` like this
requires no changes to `tbot`'s codebase:

```rust
let bot = tbot::bot!("BOT_TOKEN");

tokio::run(async {
    match bot.get_me().await {
        Ok(me) => dbg!(me),
        Err(err) => dbg!(err),
    }
});
```

> **Note**: we _do_, however, expect other changes to the codebase after
> `async`/`await` stabilization towards readability and independence
> from `tokio`.

To achieve this, `tbot` needs not to make assumptions how the future is run.
Similarly, `tbot` must be flexible enough to adapt for new patterns, idioms
and technologies with little to no codebase changes.

[telebot]: https://docs.rs/telebot/0.2.10/telebot/functions/trait.FunctionSendMessage.html#tymethod.message
[telegram-bot]: https://docs.rs/telegram-bot/0.6.1/telegram_bot/types/requests/struct.SendMessage.html#method.reply_markup

[`sendChatAction`]: https://core.telegram.org/bots/api/#sendchataction
[`sendMessage`]: https://core.telegram.org/bots/api/#sendmessage
[`InlineKeyboardButton`]: http://localhost:4000/bots/api/index.html#inlinekeyboardbutton

[`Bot`]: https://docs.rs/tbot/0.1/tbot/struct.Bot.html
[`methods`]: https://docs.rs/tbot/0.1/tbot/methods/
[`methods::SendChatAction`]: https://docs.rs/tbot/0.1/tbot/methods/struct.SendChatAction.html
[trait.Methods]: https://docs.rs/tbot/0.1/tbot/methods/trait.Methods.html
