- Why to use Session
 - - when we work with suppose gmail we login then we open inbox, open another mail or open spam mail or check drafts etc then we don't want every time to enter password username.
 -  - session help in above case. once user login it create session on every request browser send JSESSIONID which server validate and allow further.
- 
- Scenario 1 — Stateful
1. User logs in.
2. Server creates a session.
3. Browser sends JSESSIONID with subsequent requests.
4. Server retrieves the session and identifies the user. 
- --
- Scenario 2 — Stateless

1. User logs in.
2. Server issues a token.
3. Client sends the token with each request.
4. Server validates the token instead of retrieving a server-side login session.
- - - 
Authentication	How identity is established

HTTP Basic      Credentials sent with each request
Session-based	Server retrieves authentication from the session
JWT	            Server validates the token sent with each request

- - -

