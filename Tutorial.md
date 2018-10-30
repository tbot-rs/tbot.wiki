We're going to write a bot that can evaluate math expressions and send the
result in chats and inlinely.

# Installing `tbot`

Create a new crate:

```bash
cargo new tbot-example --bin
cd tbot-example
```

In your `Cargo.toml`, add this:

```toml
[dependencies]
tbot = "0.1.0"
meval = "0.2"
```

We'll use `meval` to evaluate math expressions. To work with Telegram Bots API,
you'll only need `tbot`. This is one of [our design principles][design].

<!--
  TODO: Once the post appears, add a link to it. We think that tbot will
  only be done when Rust 2018 is already out.
-->
> We assume you're using Rust 2018. If you don't know about it, read
> an introduction to the 2018 edition from the Rust team on their blog.

## Getting updates

First of all, you'll need your bot's token. If you don't have one already,
create one with [BotFather] and it will give you the token.

Once you're done with `Cargo.toml` and the token, open `src/main.rs`. First, in
`main`, we'll get our token from the envionment. We'll assume it's in
`BOT_TOKEN`:

```rust
let token = std::env::var("BOT_TOKEN").unwrap();
```

Then, we'll create a new `Bot`. We'll add a `use` so the code looks a little
better:

```rust
use tbot::Bot;
// ...
let mut bot = Bot::new(&token);
```

Our bot is going to listen to _text_ message. So, let's add a listener:

```rust
bot.on_message(|context| {
    println!("Someone sent a message!");
});
```

That's why we need `mut` on `bot`: under the hood, `on_message` will push the
handler in `bot`'s internal `Vec`. That's a trade-off for a really convenient
update subscription mechanism; see [our design principles][design] for more.
We'll learn about `context` a little later.

Though we added a listener, one thing is missing: we need to actually listen
to updates. This can be done in two ways, and polling is the simplest one, so
let's use it:

```rust
bot.start_polling();
```

Now run `cargo run` and try to send your bot a message (and ignore the warnings
for now). It won't reply you yet, but you'll see a message in your terminal that
it received a message!

## Processing updates and sending a reply

So we already receive updates, but how do we _process_ them? It's fairly easy.
Remember `context`? That's where updates are coming to. To get the text of the
message, we need `context.message`. Let's print it:

```rust
bot.on_message(|context| {
    println!("What is {}?", context.message);
});
```

Now try it out. You should now see the reply.

Let's send a reply. First, we'll construct it with
`context.send_message_in_reply`:

```rust
// ...
let reply = context
  .send_message_in_reply(&format!("You sent me {}", context.message))
  .get_request();
```

Now let's break the code into pieces and understand what's happening.

- `context.send_message_in_reply` only needs the text you want to send. You
  don't need to specify the token and the chat ID. This method will infer it
  for you. It will also reply to the processing message (if you don't want it,
  use simply `context.send_message`).
- All Telegram's methods have optional parameters, and the general constructor
  only receives the required ones. All optional parameters are set with chained
  methods, and so, we get the actual `Future` we can use with `.get_request`.

Now, since `reply` is a `Future`, we need to run it. We'll do it with
`tbot::spawn`, which is `tokio::spawn` re-exported:

```rust
// ...
tbot::spawn(reply);
```

Run your bot again. Now it will reply you.

But we actually want a math bot, not an echo one! So let's implement it now.

## Doing math

We're going to use `meval` so we won't need to do math ourselves.

```rust
use tbot::types::ParseMode::Markdown;

bot.on_message(|context| {
    // context is actually a reference, and anything in it is a reference too
    let message = match meval::eval_str(context.message) {
        Ok(result) => format!("= `{}`", result),
        Err(_) => "Whops, I couldn't evaluate your expression :(".to_string(),
    };

    let reply = context.send_message_in_reply(&message)
        .parse_mode(Markdown)
        .get_request();

    tbot::spawn(reply);
});
```

Note: we wrap the result in Markdown's backticks, so it may be easier to copy
the result in some clients (e.g. on Android). So we added
`.parse_mode(Markdown)` before getting the request.

Now the bot will evaluate experessions it receives. Try it out!

## Inline mode

Now we're going to implement the inline mode. Though other tutorials don't pay
attention to inline mode, it's actually easy.

First, ensure that your bot can accept inline updates. Go to [BotFather], choose
your bot, click `Bot Settings` → `Inline Mode`. It's off by default, so turn it
on if you didn't do it yet.

Next, we'll add another handler:

```rust
bot.on_inline(|context| ());
```

Note that for inline handlers, `context` is completely different, but we'll get
through this. Instead of `context.message`, we need to use `context.query`.
Instead of `context.send_message_in_reply`, we need to use
`context.answer_inline_query`. Through replacing the first one is easy,
the second isn't.

```rust
use tbot::types::{
    InlineQueryResult::Article,
    InputMessageContent::Text,
};
// ...
let id: u32 = 0;

bot.on_inline(|context| {
    let (title, message) = match meval::eval_str(context.message) {
        Ok(result) => (
            result.to_string(),
            format!("`{} = {}`", context.message, result),
        ),
        Err(_) => (
            "Whops...".to_string(),
            "I couldn't evaluate your expression :(".to_string(),
        ),
    };

    let reply = context.answer_inline_query([
        Article::new(
            &id.to_string(),
            &title,
            Text::new(&message).parse_mode(Markdown).into(),
        ).into(),
    ])
        .get_request();

    id += 1;

    tbot::spawn(reply);
});
```

We pass _a slice_ to `context.answer_inline_query` of `InineQueryResult`s. It
splits into 20 (at the time of writing this tutorial) variants, but we only need
one — `Article`. We need to pass an ID, so we created the `id` variable with
the initial value of `0u32`. When we answer, we stringify `id` to pass it as an
ID, and later we increment it. If you simply send a constant ID, shown results
may fail to update as the user types.

It also needs `InputMessageContent` which is divided into four types, and of all
of them we only need `Text`. We call `into` to transform `Article` and `Text`
into raw enums `tbot` can send, but working with which is harder.

Now we get the request, then send it. And voila! Your bot now can work inlinely.

## What's next?

Once you read this tutorial, you're familiar with `tbot`'s design, and you can
start writing your own bots. You may want to check our [`How-to` guides][howto]
if you need or refer to our [documentation] to look up how to use several
methods or construct some types. If you get stuck, feel free to fill an issue on
[our GitLab repository][gitlab].

[BotFather]: https://t.me/BotFather
[design]: ./Design-principles
[howto]: ./How-to
[documentation]: https://docs.rs/tbot
[gitlab]: https://gitlab.com/snejugal/tbot
