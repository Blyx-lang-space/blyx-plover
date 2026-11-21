## Gate an alert on short and long error windows

Returns [alert, short burn, long burn, long-window excess failures]. The short window must be a subset of the long window, including its good events. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `plover-demo.blyx`.
2. Type `blyx-plover-demo` and select **Plover — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
1
4
2
5
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-plover)
