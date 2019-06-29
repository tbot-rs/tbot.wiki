From the tutorial, you may know about this way to start the event loop:

```rust
let bot = tbot::bot!("BOT_TOKEN").event_loop();
// ...
bot.polling().start();
```

The same applies to webhooks. However, if you need to, there is a more
low-level to start the event loop:

```rust
let bot = tbot::bot!("BOT_TOKEN").event_loop();
// ...
let event_loop = bot.polling().into_future().map_err(|err| {
    dbg!(err);
});
tbot::run(event_loop);
```

This is basically what [`Polling::start`] does. However, this way allows you
to control how the future is executed, such as running it on your own executor
or joining `tbot`'s event loop with another event loop. This applies to
webhooks, too.

[`Polling::start`]: https://docs.rs/tbot/0.1/tbot/event_loop/struct.Polling.html#method.start
