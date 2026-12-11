# Community Subscribe-unsubscribe

> Author: @y9san9
> Complexity: simple
> Difficulty: easy

Add a button that allows users subscribe and unsubscribe from posts. This
requires small changes on backend in `CommunitySubscribersTable` (and the rest).

Instead of containing rows of subscribers it should now have a tetriary state
(row doesn't exist - means never interacted with post, subscribe - means either
clicked bell button or sent a reply, unsubscribe - clicked crossed bell button).

Tetriary state is required, so when user sends a reply to a post they explicitly
unsubscribed from, they don't get added back.

@y9san9 can implement web if someone decides to contribute to backend.
