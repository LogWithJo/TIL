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

we need to recognize the state and defined what we are working for

now we have an axios interceptor that intercepts the response and do alot of things but we need only when it intercepts for the delete note duplication request for now

the story and evolution of our problem is that "the frontend sends a two requests with the same delete note" from the same device
and the first one success but interrupted and doesn't return to frontend so frontend sends a new request again since delete note is retryable

- and here I refuse this part delete note isn't retryable not becuase it cause an database duplication error or accumulation or duplication for two request like money or notes because simply we don't need all of this effort in face a couple of milliseconds the senario is that the
  the user delete note and optimistic update runs and delete note and if the response is interupted after a few seconds a new refetch will fetch notes and show the user if the note is deleted or not
  but let's be honest this can build a state of silent error that user and developer doesn't reach why note doesn't deleted for couple of user retries

so to make a safe zone of that case we assume that delete note is retryable so when get back to the senario the frist response interupt in the return way and second response comes with note not found here backend can think wait the request returns error and the note isn't deleted so i will return it until a refetch happen then refetch come with no note found and even when the note returns to the screen after fails and before refetch the user can preess again to delete note which send a new request which offcourse will fail and this end with infintiy loop

so to solve that we add an interceptor for the second response checks if resopnse is delete note and it isn't found and it is the second request after failed one but this solution has some broken edges like that the url may be broken already so we need to check the url and may it is the first request and returns note not found but this happens becasue the user may use mboile and laptop in the same time so we won't depend on the request number so we assumed that we may rely on the message with note not found which will achieve our purpose but we faced that over time the statement may changes and the language may changees so we add a programmitic key in the response from the server returns key code with statement note-not-found which won't change overtime and this solves problem "how we know if the respone is a real faliure and not found or the request really has an error or typo"

after that we get deep in a nested problem which is if the user sends a request to delete note and the network goes down so we assume that the resopnse body found in error axios error will return undefined which may returns error if we tried to reach the nested code so we assumed to use ?. properity to keep the value undefined and doesn't return error but now we asked what should our reaction to the value undefined but we can't simply silent it because it may return with server error 500 and no code field or proxy reply with 502 with an html error page or no reply

My thinking:
I assume that this problem is solved by verifying by the status code to filter for every respone each actions simply for server error with status code 500 it is retryable in silent before even get deep into this nested case and proxy error also is retryable and this filtration happens in the surface but no reply arrived and network is off will return status code undefined

to simply check separately between no reply at all and a reply that lacks to code is using error.response is state of error.response if tit is undefined so this is network down but if error.response has an object so it lacks a code

if the error.response is undefined this means that network error so a toast msg says "check your connection" is fine but if error.response is ok but without code so this is a server error because it doesn't attach the code and i can't imagine what cases let the server do the operation and respond without sending the code so i can't define what is mean by returning error without the code

ok wait a second i have recognised a meaning but i donn't whither true or false. the error.response is ok without code this means that the operation of out the note is deleted and we can't find it the problem now is that the note really not found the url that the frontend sends is not found so this means an error

but let's assume that the error is a typo in the url this isn't the mistake of the user it is the developer mistake so the error doesn't need to appear to the user it needs to be sended to an error log database but now there is a user waiting for the note deletion but it doesn't happen and it isn't his mistake

an imagination senario is a toast msg error say anything but it's main reason is simply to say to the user an error happend instead of no repsone at all

missing idea:
we said that if the second request returns note not found so we achieved what we want so don't show toast msg and keep it silent and keep optimistic udpate runs until new refetch

===============================================================================

1. what would my recognization do if it gets alive in an app with rule "500 is retryable"??

- If we assume that the server returns an internal server error with status code 500 and the frontned retry on status code 500
  so when the user press delete note a request is send for the server and based on our rules server returns internal error and as rules when response arrive to frontend with status code 500 silently try again and a infinity loop start ( except if the apiclient has a max retries )
  and the user won't notice anything happens and the note isn't deleted forever

2. what is my fix to my logic about retrying internal server error respnoses??

- putting a retrying limit for 3 retries is fine and with a toast msg appears on the fails of third retry 'somehtig gone unexpected' is fine so a new refetch happne ( and if there is really a problem in the backend the refetch will also fails ) and if it returns succeess it will return with the note undeleted and if the user tried again it will loop in the same logic with no fix forever

======================================================================

the server will be at the same state if the 2000 request arrive it can only proceed 500 requests only so a 1500 requests returns internal error but the retries strategy for now doesn't depend on time so after the response arrive instantly a new request fire at the same minute so the server will recive the same 1500 and proceed only 500 ( it will contiue as that if the server is hero and have done the old 500 requests ) but if the server is still proceeding the same old 500 requests the upcoming 1500 request will return also internal error and the same case for retry 3

so we need to put a timing gaps between every retry to let server take time to proceed and finish the old existing requests

=========================================================================

rule: frontend uses a fallback strategy ( exponential backoff (1s, 2s, 3s) ), and server limit is 500 requests
when a 1500 requests arrives the server at the same time the server will take the first 500 and returns error to the rest but after 1s a new 1000 retries requests is send to the server so it take 500 and return error to 500 and after 2s a 500 requests is sent to the server so it takes them
but this is impossible imagination because for every 1s there is new fresh requests hasn't start retries yet ( there is alot of user actions )

here jitter come it uses things like Math.random() for every retry gap time so requests has more percentage to succeed than exponential backoff because more requests are sent in different timers so they let the server to take more rest to continue

=============================================================================

- 401 => never retry, this means that the user has typed the password or the email so retry request with the same variables will return the same reponse or the user is logout and it isn't autherized to request a specific note so he need to login
- 422 => I don't know this failure ( i haven't seen before ): but it has the same logic as 401 the data is invalid so retrying won't change the response
- 429 => sending many requests doesn't make a notice about worng information just retry after longer time will solve the problem
- 503 => it may occur due to server overloaded ( i don't know wither there is a difference between 500 and 503 and if this is true or not ) but i know that any status code 5xx is server error and most of them is retryable

============================================================================

- 500 vs 503

- 500 => it is a bug in the server code so retrying won't change the server code ( won't return success ) so 500 is unretryable
- 503 => it happen due to overloading the server so retrying after dynamic gap time may return success

- 401 => login - refresh

==============================================================================

- Retry Strategies

question: how long does this codes live in server ... forever ?? or not what trigger removes it
when we use idempotency key it is more safe so we can retry 500 safely without wondering about duplications so when the first request fails with a 500 it should retry with the same key because if it uses another key so this technique will fails and loses it's advantage it's logic is no duplications so sending new key with retry the same request will let server to create a new note ( if the first request has recived the server if not it will be the first note ) so it won't safe duplications by this way
then the user create a new note this is a fresh request create note request with a distinct id ( and it will use the same id for retries if the first request fails )

============================================================================

i can't understand in our conversation now we discuss a problem where the user saves note and it returns error but the phones now disconnect from the internet and finally returns after two days

variables: server removes the key after 24 hours

problem: now we need to save the note and never remove it but also we don't know if the server saves it from 2 days ago or not and we don't want to remove it to enhance user experience

solutions: we assumed that we can refetch the fresh notes and then compare the created in the frontend with the notes exists in server information but the problem now is what we will compare with??

we discuss the notes response to know which will we eliminate and which will help us

{
"status": 200, // won't help us
"statusText": "OK", // won't help use
"headers": {
"Content-Type": "application/json; charset=utf-8", // won't help us
"Content-Length": "142", // won't help us
"Date": "Sun, 06 Dec 2026 20:14:00 GMT", // won't help use
"Cache-Control": "no-store", // won't help us
"ETag": "\"1a2b3c4d5e6f\"", // won't help us
"X-Request-Id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d" // won't help us
},
"body": {
"id": "number", // is simulated with fake one in frontend and generated in frontend
"title": "string", // can duplicates
"category": "string", // can duplicates
"content": "string", // can duplicates
"userId": "number", // won't help us
"isPin": "boolean", // won't help us
"createdAt": "string (ISO-8601 Date)", // can differ from region to region
"updatedAt": "string (ISO-8601 Date)" // can differ from region to region
}
}

so i don't know how to compare it and to return to your quesstion i can't understand you how to we will get the key from backend even it is delete

=============================================================================================================================

Question: The user of that one screen turns off their wifi and presses a button. Using what you learned about undefined, what happens in that screen, and how likely is anyone to notice during testing?

first we need to define the state of the user and reactions happen to user action and put an imagination senario

the user use a screen with an error normalize code

```js
catch (error) {
  const code = error.response.data.code;   // no check, no ?.
  // ...
}
```

instead of

```js
catch (error) {
  const code = error.response.data.code;   // no check, no ?.
  // ...
}
```

which means that this code won't check it's happen due to network error or not
ok i have noticed that the developer didn't user ?. and used . so i will assume that this is a real bug
ok now when the user try to make this action without an internet connection error.response will be undefined which means that eror.response.data.code without ?. will return a global app erro cannot read properities of undefined

============================================================================================================

the response of 404:

```js
{
  cause: "";
  isNetworkDown: false;
  msg: "Request failed with status code 404";
  retry: false;
  status: 404;
  toast: false;
}
```

and all fields are true except the cause and the toast and i have solved it in the code
and the user doesn't see any thing in 404 because toast is false and retry is false this means ignores silently
but after my code refactor it outputs

```js
cause: "Not found";
isNetworkDown: false;
msg: "Request failed with status code 404";
retry: false;
status: 404;
toast: true;
```

which is valid

=================================================================================================

the response of delete not found now is

```js
{
  cause: "Not found";
  isNetworkDown: false;
  msg: "Request failed with status code 404";
  retry: false;
  status: 404;
  toast: false;
}
```

but this what we want becuase note not found with delete is an achievement as we say so i will keep the same logic but with some filtration and i also will add toast true with the last filter if all what we expected to happen fail so the user know that there is an error
in note not found with delete method the response is ignored and the user won't notice any thing ( because he will do what he want and delete the note even with optimistic updates )
so my updated code is

```js
function getError(e: AxiosError) {
  const { message, response, status, config } = e;
  const data = {
    cause: "",
    status,
    retry: false,
    toast: false,
    msg: message,
    isNetworkDown: false,
  };
  if (!response) {
    data.cause = "network down";
    data.retry = true;
    data.isNetworkDown = true;
    data.toast = true;
  } else if (status === 401 || status === 429 || status === 404) {
    data.cause =
      status === 401
        ? "unautherized"
        : status === 429
          ? "forbidden"
          : "Not found";
    data.toast = true;
  } else if (status === 500 || status === 503) {
    data.cause = "server down";
    data.retry = true;
  } else if (
    response.data?.code === "NOTE_NOT_FOUND" &&
    config?.method === "DELETE"
  ) {
    data.cause = "note not found";
    // but we should now stop it silently because we achieve what we want so i will keep retry and false as what they are now
  } else {
    data.toast = true;
  }
  return data;
}
```

==========================================================================================================

the output of your input is:

```js
{
  cause: "Not found";
  isNetworkDown: false;
  msg: "Request failed with status code 404";
  retry: false;
  status: 404;
  toast: true;
}
```

but i have found the problem i will shift 404 to the last filter which filters if the note not found really or not

```js
function getError(e: AxiosError) {
  const { message, response, status, config } = e;
  const data = {
    cause: "",
    status,
    retry: false,
    toast: false,
    msg: message,
    isNetworkDown: false,
  };
  if (!response) {
    data.cause = "network down";
    data.retry = true;
    data.isNetworkDown = true;
    data.toast = true;
  } else if (status === 401 || status === 429) {
    data.cause = status === 401 ? "unautherized" : "forbidden";
    data.toast = true;
  } else if (status === 500 || status === 503) {
    data.cause = "server down";
    data.retry = true;
  } else if (
    response.data?.code === "NOTE_NOT_FOUND" &&
    config?.method === "DELETE" &&
    status === 404
  ) {
    data.cause = "note not found";
    // but we should now stop it silently because we achieve what we want so i will keep retry and false as what they are now
  } else {
    data.toast = true;
  }
  return data;
}
```

now your test output

```js
{cause: 'note not found', status: 404, retry: false, toast: false, msg: 'Request failed with status code 404',}
```

which is correct

==========================================================================================================

the output:

```js
{cause: "",
isNetworkDown: false,
msg: "Request failed with status code 404",
retry: false,
status: 404,
toast: true,
}
```

the branch produced it is the last filter which is the last else
comparing against "DELETE" is invalid so we need to compare the content not cases
so i added this line config?.method?.toUpperCase() === "DELETE" &&

==========================================================================================================

console.log(response.cause === "Unauthorized"); returns false

yeah this is very dangerous for any developer and any real developer has a brain won't use .cause to compare to any thing programaticaly an real developer knows that response.cause is created for appearing for user in toast or any thing neither to compare

so the right approach is to compare with a status code a global known code unchangable ( until the world change it ) to compare with
so console.log(response.code === 401) return true so redirect to login and trust it

==========================================================================================================

## UpComing Sub-Topics:

1. [+] Restricting cause to an exact list of allowed values (this bridges into Typed API errors)
2. [ ] Separating human-facing text from the technical msg that Axios provides
3. [ ] Handling 422 (invalid data): the function has no branch for it yet
4. [ ] 429 handling: your code labels it "forbidden" (that's 403), and it should read Retry-After
5. [ ] 401 as "session expired" vs "wrong password", which need different reactions
6. [ ] Failures that aren't normal HTTP errors: timeouts, cancelled requests, errors that aren't Axios errors
7. [ ] Where the function lives: as an Axios interceptor or a helper, and how errors get passed onward
8. [ ] Logging unknown failures (like a typo'd route) for the developer
9. [ ] Passing the server's code through to the output object

==========================================================================================================

the request 404 not found with method delete with code note_not_found returns:

```js
cause: "";
isNetworkDown: false;
msg: "Request failed with status code 404";
retry: false;
status: undefined;
toast: true;
```

what is expected to return:

```
1. cause:         note not found                     // different
2. isNetworkDown: false                              // the same
3. msg:           "request failed with stat........" // the same
4. retry:         false                              // the same
5. status:        404                                // different
6. toast:         false                              // different
```

so the difference between the output and what expected to output is the (cause, status, toast)
which line of filter lines output that
before we go with filtration process i will map the function and write down it's filtration is plain text

```
INPUT: AxiosError (e)
DEFAULTS:
  cause         = ""
  status        = undefined
  retry         = false
  toast         = false
  msg           = e.message
  isNetworkDown = false

--------------------------------------------------------------------------------
1. NO RESPONSE (!response)
   -> status        = e.status
   -> cause         = "network down"
   -> retry         = true
   -> isNetworkDown = true
   -> toast         = true

2. STATUS IS 401 (UNAUTHORIZED) OR 403 (FORBIDDEN)
   -> cause         = 401 ? "unauthorized" : "forbidden"
   -> toast         = true
   (retry = false, status = undefined)

3. STATUS IS 500 OR 503 (SERVER ERROR)
   -> cause         = "server down"
   -> retry         = true
   (toast = false, status = undefined)

4. DELETE + STATUS 404 + DATA.CODE === "note not found"
   -> cause         = "note not found"
   (silent stop: retry = false, toast = false, status = undefined)

5. FALLBACK (ALL OTHER RESPONSES)
   -> toast         = true
   (cause = "", retry = false, status = undefined)
--------------------------------------------------------------------------------
RETURN: data
```

also before we map we need to set input variables to know what we are filtering

```
message : "Request failed with status code 404"
code : "ERR_BAD_REQUEST"
config : deleteConfig
├─ url : "/api/notes/123"
├─ method : "delete"
└─ headers : AxiosHeaders {}
request : {}
response :
  ├─ status : 404
  ├─ statusText : "Not Found"
  ├─ headers : AxiosHeaders {}
  ├─ config : deleteConfig
  └─ data : { code: "NOTE_NOT_FOUND" }
```

ok let's go deep in filtration process
first layer: Q: is response body undefined?? A: no it has status and it's all properities
second layer: Q: is status code 401 or 403?? A: no status code is 404
third layer: Q: is status code 500 or 503?? A: no status code is 404
fourth layer: Q: is request mothod is delete and your status is 404 and data.code is note not found A: yes, method is delete and status is 404 and code is note_not_found
output: cause is set to note not found and the rest is at the same and status undefined

the problem logic: I have mistaked and wrote the error cause note not found and used the same to run the compare between the code key
the fix is to write it as NOTE_NOT_FOUND: "NOTE_NOT_FOUND", in error keys
and also i note that the data.status = status; runs only if in response first filteration so i have removed it and put it in the object creation
the output after test:

```js
{
  cause: 'NOTE_NOT_FOUND',
  status: 404,
  retry: false,
  toast: false,
  msg: 'Request failed with status code 404',
  isNetworkDown: false
}
```

what is expected to return:

```
1. cause:         note not found                     // the same
2. isNetworkDown: false                              // the same
3. msg:           "request failed with stat........" // the same
4. retry:         false                              // the same
5. status:        404                                // the same
6. toast:         false                              // the same
```

so the fixes go as expected

---
