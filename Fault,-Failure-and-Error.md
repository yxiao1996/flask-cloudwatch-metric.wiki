Among the metrics decorators in this extension, there's one decorator called `fault_failure_error`. This decorator helps your application to emit metrics when it encounters issues. To be more specific, this metrics decorator emits 3 possible metrics:

1. fault: a count metrics with a `Fault` dimension
1. failure: a count metrics with a `Failure` dimension
1. error: a count metrics with a `Error dimension`

For those who don't have experience working on backend web services, you might wonder why do we need to emit 3 different metrics just to track how many requests were failed. This wiki will try to answer this question and give some guidance on how these metrics can help you better monitor and improve you application.

### Why 3 different metrics?

It's definitely possible to only have one metric to reflect all the failed requests your application have encountered. However, that metric maybe not super useful due to 1 reason: user error is mixed together with system fault. You might ask why this is bad and why do we want to split these 2 cases. The reason why we want to distinguish between user errors and system internal faults is not because they are interesting to look at, it is because they points to totally different directions of investigation if we want to reduce the amount of issues the application have. 

To illustrate the above statement with an example, let's consider the following case: say you have an application that enables customers to store files and retrieve it later(imagine google drive, dropbox, etc.). A typical user error in this scenario will be a customer asking to retrieve a file which doesn't exist in the backend storage. For example, a customer previously stores 3 files("FileA", "FileB" and "FileC"). However, when retrieving file, the customer is asking for "FileD". In this case, although the application can't serve the request to retrieve "FileD", it is not the application's problem. Instead, it is the user's problem to put in an invalid file name and ask the application to retrieve it. On the other hand, a typical internal fault in the system could be database read failure. When the backend data storage of the application is not responsive, the application will not be able to serve customer requests even if the requests are perfectly valid. 

Here comes the important part: the way you handle user error should be different from the way you handle internal system faults. Continue with the above example, if you see a bunch of user errors caused by some customers putting in invalid file name in your application, you may not need to worry a lot, or at least it's not an emergency. Probably your UI is not very intuitive which cause the user to put in invalid input, but those are the kind of problems that we gradually improve in the future. However, if we see a bunch of system faults coming up, it could be an emergency, depending on how big the spike is. Potentially the database is running hot or even throttling your request, or you have a bug in one of your dependency libraries. For these issues, we usually need to react immediately to resolve the problem.

Now we've answer the question on why do we need to distinguish between fault and error, the next question is: what is failure and why do we need to know it?



### Now I have the metrics, how can I use them?