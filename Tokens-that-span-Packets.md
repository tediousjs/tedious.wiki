Tokens may span more than one TDS packet. There are multiple means of dealing with this.

All of the approaches below assume the use of some form of tracking buffer (like [readable-tracking-buffer.coffee](https://github.com/pekim/tedious/blob/master/src/tracking-buffer/readable-tracking-buffer.coffee)). 
This keeps track of the current position in a buffer, reads values (ints, floats, strings) from the current position, and advances the current position.

### Accumulate all of a message's packets before processing the complete message.
This is probably the simplest approach to implement, but could use a _lot_ of memory.

Consider a case where a select statement returns 1,000,000 rows each of which is 10KB of data.
That comes to about 10GB of data (not allowing for the overheads of the packets and tokens).
That's a lot of memory.
This may be an extreme case, but there's no reason why tedious shouldn't try to support it.

### Fully async reading from tracking buffer
All tracking buffer functions that read values take a callback, that is only called when the data is available.

```
    trackingBuffer.readUInt32LE(function(err, value) {
        // Use the value.
        // Often this will mean calling another async read... function.
    });
```

If the value extends past the end of the current packet, no worries.
When the next packet arrives, enough data will hopefully be available to satisfy the read and the callback can be called with the value. For long values (for example strings), it may be that multiple packets have to arrive (and be accumulated) before the read can be satisfied.

This approach is great in some ways; it could be considered idiomatic node. However the code will be more complicated (affecting many source files), and it will incur overhead. Whether that overhead would be significant would be difficult to tell without implementing the strategy.

### Process tokens in packets as packets arrive - rolling back to the start of a token if necessary
When a packet is available, start processing tokens, calling ```read...``` functions on a tracking buffer.
If a ```read...``` finds that it needs to read past the end of the buffer, an exception is thrown.
If the exception is caught, the processing is wound back to the start of the token.
When another packet is received, the processing for the token is tried again.

This a somewhat ugly approach, but it's a not too unreasonable compromise between the first two approaches.
It's the one currently used by tedious.
(See [token-stream-parser.coffer](https://github.com/pekim/tedious/blob/master/src/token/token-stream-parser.coffee).)

It could be improved by removing the exception throwing and catching.
Instead of throwing an error when there is not enough data left in the buffer, the return value from the ```read...``` functions in [readable-tracking-buffer.coffee](https://github.com/pekim/tedious/blob/master/src/tracking-buffer/readable-tracking-buffer.coffee) could indicate this by being ```null```.
Each of the callers of these functions would have to check the return value for null, and return null to their caller, and so on.
This would affect a lot of functions across several files, all the way from [readable-tracking-buffer.coffee](https://github.com/pekim/tedious/blob/master/src/tracking-buffer/readable-tracking-buffer.coffee), through all token parsing, right the way back to [token-stream-parser.coffee](https://github.com/pekim/tedious/blob/master/src/token/token-stream-parser.coffee).
If any of the affected functions currently support a return value of ```null``` then a slight refinement to the strategy might be required.