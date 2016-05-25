![Welcome](wiki/img/transactions-header.png)

Transactions are the primary way CognitiveVR collects data from your product. Sending custom events with our platform is as easy as adding a line of code.

**There is no need to add custom events on our dashboard. Simply send transactions and our platform will automatically contextualize them, no set-up required.**

---

Transactions are the primary way CognitiveVR collects telemetry and events. A transaction can be an Instantaneous Transaction, or it can hold multiple nested events within an Extended Transaction.

### Instant Transactions

Instant transactions are sent with a simple line of code:

```C#
CognitiveVR.Instrumentation.Transaction("Ninja Star Thrown").beginAndEnd();
```

Result:

![Instant Transaction](wiki/img/InstantaneousTransaction.png)

### Extended Transactions

Extended Transactions are longer form transactions that can be anything from in-game purchase events, to boss battles, to actual game sessions. In this example, we treat an entire game session as an Extended Transaction. We `begin()` the transaction in our when we start our game:

```C#
private void _StartGame()
  {
    CognitiveVR.Instrumentation.Transaction("game").begin();
  }
```

When the game session is finished, we send our data and ```.end()``` the transaction. In this case, we create a simple ```Dictionary``` to package our game score and win outcome.

```C#
private void _FinishGame(bool won)
  {
    CognitiveVR.Instrumentation.Transaction("game")
      .setProperties(new Dictionary<string, object> {
        { "didUserWin", won },
        { "userScore", _GetScore() }
      })
      .end();
  }
```


#### Nested Transactions

Coming soon!
