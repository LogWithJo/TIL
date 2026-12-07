# Question 1: In Axios, what does the error object look like when the server responds with 500, responds with 404, or the user's wifi drops mid-request, and how would your code tell them apart?

- **500 response:** The error has a `status` key equal to `500` and `message` is `undefined`.
- **404 response:** The error has a `status` key equal to `404` and `message` is `undefined`.
- **Network drop:** The error has no `status` key and no `message` (expected, though uncertain).

# Question 2: Your app gets a 401 from one endpoint and a 403 from another. What does each one mean, and what should the frontend do differently in each case?

- **401 (Unauthorized):** Retrying will fail; the user should try logging in again.
- **403 (Forbidden):** You do not have permission, so retrying will fail again.

# Question 3: A POST /orders request times out and your code gets no response at all. Would you automatically retry it? Why or why not, and would your answer change for a GET /orders?

- **Auto-retry POST:** No. Retrying a POST without a response risks creating duplicate orders.
- **Handling strategy:** Stop after one attempt, apply an optimistic update on the frontend, and invalidate queries to refetch and verify whether the order was added. If it was not added, let the user try again manually.

# Question 4: A component calls JSON.parse(undefined) inside its render function and throws. Separately, a button click handler calls an API that fails with a 500. Which of these two errors would a React error boundary catch, and why?

- I don't know.

# Question 5: Your app has 40 different mutations across many components, and you want the user to see an error message when one fails. Where would you put that error handling, and what are the tradeoffs?

- Put it in the TanStack Query options that define the action to take after a mutation fails.

# Question 6: In a catch (error) block after a failed Axios call, write the exact expressions you would use to read (a) the HTTP status code and (b) the error message the server sent in its response body.

- Narrow the unknown error with `if (!(error instanceof AxiosError)) return;`, then read `error.status` and `error.message`.
- _(Initial code attempt included `await req.json()`, which was later removed.)_

# Question 7: In your original version, what exactly was req, what happened when req.json() ran on a healthy 200 response, and which part of your code ended up handling that?

- `req` was the resolved `AxiosResponse` object containing `data`, `status`, `statusText`, `headers`, `config`, and `request`.
- Calling `.json()` on that object threw an error.

# Question 8: Take your original version, where req.json() throws on a healthy 200. Trace what happens inside your catch block. Does the instanceof AxiosError check pass, and what does the user or the console end up seeing?

- _(Tested against a 404 endpoint instead of a 200 response, logging `'pending'`, `'approved'`, the status, and the message.)_

# Question 9: Suppose you put your original req.json() line back and point the request at a URL that returns 200. Predict which console.log lines would appear and which would not, with your reasoning.

- **`done1`:** Runs because `apiClient.get('/posts')` succeeds.
- **`done2` and `req`:** Do not run because `req.json()` throws an error right before them.
- **`pending`:** Runs because execution jumps to the `catch` block.
- **`TypeError: req.json is not a function`:** Logged as the caught error.
- **`refused`:** Runs because the error is a `TypeError`, not an `AxiosError`.
- **`approved` and status/message logs:** Do not run because execution returns early inside the `if` block.

# Question 10: Take your original code without console.log(error). If req.json() threw on every request in production, what would the user and the developer actually see, and what does that tell you about how a catch block should treat errors it doesn't recognize?

- **What the user sees:** A fallback message on the home page reading `"failed to load posts"`.
- **What the developer sees:** Nothing, unless they added a `console.log`, because the network request itself succeeded.
- **Takeaway for `catch` blocks:** They should focus on response errors rather than developer/code errors.

# Question 11: What would you change in the `if (!(error instanceof AxiosError)) return;` line so that an error you don't recognize is never silently lost, and why would your change be better?

- **Change:** Add `console.log(error)` at the top of the `catch` block so every incoming error can be tracked.
- **Why it is better:** Non-`AxiosError` failures are no longer silently lost.

# Question 12: In that scenario, who actually sees your console.log(error) output, and what happens to the user's screen after the catch block finishes?

- _(Left blank.)_

# Question 13: When your code runs in a real user's browser on their own laptop, whose browser console does `console.log(error)` write to, and what happens to the user's screen after the catch block finishes?

- **Who sees `console.log`:** Only the developer sees it.
- **What happens to the user's screen:** If the backend sends an error message, it appears to the user as `"Failed to load posts."`

# Question 14: Given that console.log only reaches the user's own console, what would you add to your catch block so that you find out when this TypeError happens on a real user's device?

- Send a new network request from the catch block to log the error in a database so you can inspect and fix it later.

# Question 15: What could go wrong if that logging request fails too, and what would you do so the logging call itself doesn't cause new problems?

- **What goes wrong:** Both the main request and the logging request fail for the same underlying reason (such as a dropped or slow network).
- **Solution:** Do not keep retrying the log immediately; save the error in `localStorage` and send it later once the network returns (similar to how Sentry handles offline queuing).

# Question 16: Suppose your logging request goes through the same apiClient, which has a response interceptor that reports any failed request to your logging endpoint. What happens when the logging request itself fails?

- A logging request is low priority and should not be retried aggressively, though whatever disrupted the main request will likely disrupt the logging request as well.

# Question 17: Trace it step by step: the network goes down, a normal request fails, the interceptor sends a log request, and that log request also fails. What does the interceptor do with that failure, and what happens next?

- **Logging flow:** Retry logging up to 3 times; if all fail, save the log in `localStorage` and stop.
- **Client impact:** The user experiences a freeze in the app, affecting either that specific request or the entire application.

# Question 18: When the log request fails, does the interceptor run for that failure too? If it does, what does it do in response?

- **End-to-end simulation:**
  1. User clicks **"Buy Now"** -> React Query sends the request via Axios -> server returns an unexpected error -> frontend retries 3 times -> all fail.
  2. Axios interceptor catches the failure and sends a logging request -> logging request fails -> interceptor retries logging 3 times -> all fail.
  3. Interceptor saves the log to `localStorage`, halts both request chains, and triggers an error popup in the UI.
  4. **If the user refreshes and retries successfully:** The interceptor checks `localStorage` for saved logs and flushes them to the server.
  5. **If the user refreshes and it fails again:** The same log gets duplicated in `localStorage`, the UI makes no progress, and Sentry never receives the error.

# Question 19: What would you change in the design so the interceptor never reacts to failures of the log request itself? Describe one concrete mechanism.

- Save the error to `localStorage` first, then send the logging request; if the logging request fails or succeeds, do nothing afterward.

---

# Question 20: How could you use `error.config` to let the interceptor recognize that the failed request was the log request, so that it skips its logging logic? Describe what you would check, and where that value would come from.

- ok after searching i will include a line

```js
isLogRequest: true;
```

which will doesn't affect the backend but if it returns to the frontned i will check in the axios interceptor on error if (isLogRequest) Promise.reject()

# Question 21: Write the error handler of your response interceptor so that it skips its logging logic when the failed request was the log request, and still passes the failure on to whoever made that request. Use real syntax, including where the flag is read from and what the handler returns on each path.

apiClient.interceptors.response.use(
(res) => res,
(error: AxiosError) => {
if (error.config?.url?.includes('/log')) {
console.log('');
Promise.reject();
return;
}

    // else if there is any error it will be directed to fire a new log req

},
);

# Question 27: The API returns a 401 for one request and a 403 for another. What should the frontend do differently in each case? Think about what the user sees or where they end up.

first meaning:
401 => the server doesn't know who are you
403 => the server know you but you don't have the permision

second 401 senario:
if user is logged in the frontend must send a request to refresh the token and if there isn't it must log the user out
if the user is logged out already nothing happen
and doesn't send any retries

third 403 senario:
if the user trying to delete or do anything it will returns 403 which the frontend tells the user you don't have the permision and return the data if there is an optimistic updates
and never retries
