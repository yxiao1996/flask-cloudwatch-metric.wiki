Among the metrics decorators in this extension, there's one decorator called `fault_failure_error`. This decorator helps your application to emit metrics when it encounters issues. To be more specific, this metrics decorator emits 3 possible metrics:

1. fault: a count metrics with a `Fault` dimension
1. failure: a count metrics with a `Failure` dimension
1. error: a count metrics with a `Error dimension`

For those who don't have experience working on backend web services, you might wonder why do we need to emit 3 different metrics just to track how many requests were failed. This wiki will try to answer this question and give some guidance on how these metrics can help you better monitor and improve you application.

### Why 3 different metrics?

### Now I have the metrics, how can I use them?