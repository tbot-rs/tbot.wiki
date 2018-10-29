We're going to write a bot that can calucalate simple math problems of one
operation (and one of `+`, `-`, `*`, `/`) and send the result in chats and
inlinely.

# Instaling `tbot`

Create a new crate:

```bash
cargo new tbot-example --bin
cd tbot-example
```

In your `Cargo.toml`, add this:

```toml
[dependencies]
tbot = "0.1.0"
```

Yes, you'll only need `tbot` to work with its API. This is one of
[our design principles][design].

<!--
  TODO: Once the post appears, add a link to it. We think that tbot will
  only be done when Rust 2018 is already out.
-->
> We'll be assuming you're using Rust 2018. If you're not aware of it, read
> an introduction to the 2018 edition from the Rust team on their blog.

## Getting updates

First of all, you need your bot's token. If you don't have one already,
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
use tbot::{Bot, prelude::*};
// ...
let mut bot = Bot::new(&token);
```

We also brought `prelude` in scope. We'll be working wuth `Future`s, and `tbot`
re-exports this trait for your convenience. `mut` is also needed, we'll cover
it in a bit.

Our bot is going to listen to _text_ message. So, let's add a listener:

```rust
bot.on_message(|context| {
    println!("Someone sent a message!");
});
```

That's why we need `mut`: under the hood, `on_message` will push the handler
in `bot`'s internal `Vec`. That's a trade-off for a really convenient update
subscription mechanism, see [our design principles][desing] for more. We'll
learn about `context` in a few moments.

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
})
```

Now try it out. You should now see the reply.

Let's send a reply. First, we'll construct it with
`context.send_message_in_reply`:

```rust
// ...
let reply = context
  .send_message_in_reply(&format!("You sent me {}", context.message))
  .get_request()
  .unwrap();
```

Now let's break the code into pieces and understand what's happening.

- `context.send_message_in_reply` only needs the text you want to send. You
  don't need to specify the token and the chat ID. This method will infer it
  for you. It will also reply to the processing message (if you don't want it,
  use simply `context.send_message`).
- All Telegram's methods have optional parameters, and the general constructor
  only receives the required ones. All optional parameters are set with chained
  methods, and so, we get the actual `Future` we can use with `.get_request`.
- `.get_request` returns a `Result` because under the hood, TLS initialization
  may fail. We don't think it'll ever happen, but we don't want to panic and not
  let you handle this error easily.

Now, since `reply` is a `Future`, we need to run it. We'll do it with
`tbot::spawn`:

```rust
// ...
tbot::spawn(reply);
```

Run your bot again. Now, it will reply you.

But we actually want a math bot, not an echo one! So, let's implement it now.

## Doing math

First of all, we'll need a parser. We'll just give it to you already
implemented, because writing parsers is out of this tutorial:

```rust
#[derive(Debug)]
enum Problem {
    Add(f64, f64),
    Sub(f64, f64),
    Mul(f64, f64),
    Div(f64, f64),
}

fn parse_number(number: &str) -> Result<f64, String> {
    if number.trim() == "" {
        return Err("A number is missing".to_string());
    }

    match number.trim().parse() {
        Ok(n) => Ok(n),
        Err(_) => Err(format!("`{}` is not a valid number", number))
    }
}

fn parse_problem(string: &str) -> Result<Problem, String> {
    let string = string.trim();

    if string.len() < 3 {
        return Err("The problem is too short".to_string());
    }

    // To support negative numbers, we'll only start searcing for the operator
    // only from the second char.
    let op_index = string[1..].find(|x| {
        x == '+' || x == '-' || x == '*' || x == '/'
    });

    let op_index = match op_index {
        Some(x) => x + 1,
        None => return Err("Couldn't find any operator".to_string()),
    };

    let first = parse_number(&string[..op_index])?;
    let second = parse_number(&string[op_index + 1 ..])?;
    // `find` should've returned a valid index; yet we're only looking for
    // a one-byte char.
    let operator = string.as_bytes()[op_index] as char;

    match operator {
        '+' => Ok(Problem::Add(first, second)),
        '-' => Ok(Problem::Sub(first, second)),
        '*' => Ok(Problem::Mul(first, second)),
        '/' => Ok(Problem::Div(first, second)),
        _ => unreachable!(),
    }
}
```

We'll need an interpreter as well. it's extremely easy:

```rust
fn calc(problem: &Problem) -> f64 {
    match problem {
        &Problem::Add(a, b) => a + b,
        &Problem::Sub(a, b) => a - b,
        &Problem::Mul(a, b) => a * b,
        &Problem::Div(a, b) => a / b,
    }
}
```

And to make messages nice, we'll need this function:

```rust
fn operator_char(problem: &problem) -> char {
    match problem {
        &Problem::Add(a, b) => '+',
        &Problem::Sub(a, b) => '–',
        &Problem::Mul(a, b) => '×',
        &Problem::Div(a, b) => '÷',
    }
}
```

Now, we'll make our bot actually calc. First, we pass the message to the parser.
If it fails, we send an error. If not, we'll calculate the result and send it:

```rust
use tbot::types::ParseMode::Markdown;

bot.on_message(|context| {
    // context is actually a reference, and anything in it is a reference too
    let message = match parse_problem(context.message) {
        Some(problem) => format!(
            "`{a} {operator} {b} = {result}`",
            a = problem.0,
            b = problem.1,
            operator = operator_char(&problem),
            result = calc(&problem),
        ),
        Err(error) => {
            format!("Whops, an error happened: {}", error)
        },
    };

    let reply = context.send_message_in_reply(&message)
        .parse_mode(Markdown)
        .get_request()
        .unwrap();

    tbot::spawn(reply);
});
```

Note: we've used Markdown markup in some places, and then we set `parse_mode` to
`ParseMode::Markdown`. 

Now the bot should actually calculate the problems you send it. Decimals,
negatives will work too, and it can deal with whitespaces.

## Inline mode

Now we're going to implement the inline mode. Though it may seem complicated and
other tutorials won't pay attention to inline mode, it's actually easy, though
you need to pay attention to a few things.

First, ensure that your bot can accept inline updates. Go to [BotFather], choose
your bot, click `Bot Settings` → `Inline Mode`. It's off by default, so turn it
on if you didn't do it yet.

Now, we'll add another handler:

```rust
bot.on_inline(|context| ());
```

Note that for inline handlers, context is completely different, but we'll get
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

bot.on_inline(|context| {
    let (title, message) = match parse_problem(context.message) {
        Some(problem) => {
            let result = calc(&problem);
            let title = format!("= {}", result);
            let message = format!(
                "`{a} {operator} {b} = {result}`",
                a = problem.0,
                b = problem.1,
                operator = operator_char(&problem),
                result = result,
            );

            (title, message)
        },
        Err(error) => (
            "Error".to_string(),
            format!("Whops, an error happened: {}", error),
        ),
    };

    let reply = context.answer_inline_query([
        Article::new(
            "0",
            &title,
            Text::new(&message).parse_mode(Markdown).into()
        ).into(),
    ])
        .get_request()
        .unwrap();

    tbot::spawn(reply);
});
```

We pass _a slice_ to `context.answer_inline_query` of `InineQueryResult`s. It
splits into 20 (at the time of writing this tutorial) variants, but we only need
one — `Article`. We need to pass an ID, but we actually don't care about it, so
you pass whatever you want (an empty string may not work though). And it also
needs `InputMessageContent`, which is divided into four types, and of all of
them we only need `InputMessageContent::Text`. We call `into` to transform
`Article` and `Text` we've created into a raw enum which is already harder to
work with.

Thankfully, this is enough. We get the request and unwrap it, then send it.
And voila! Your bot now can work inlinely.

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
