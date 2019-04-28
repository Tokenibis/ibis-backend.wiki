The primary interface occurs through a GraphQL interface, which is only accessible after authentication. The GraphQL endpoint exposes access to the underlying database with a few expansions and restrictions to enforce the business logic. The (hopefully) comprehensive allowable  actions are as follows:

* Created
    * common
        * active user's user_id is implied for all actions
    * exchange - allow all
        * exception: forbid type “withdrawal” if no nonprofit is associated with user_id
        * exception: forbid amounts outside of min-max range
        * exception: forbid type “withdrawal” if balance will drop below 0
        * exception: require proof of payment if type “deposit”
    * transaction - allow all
        * exception: forbid amounts outside of min-max range
        * exception: forbid if balance will drop below 0
        * exception: forbid transactions to self
    * follow/upvote/downvote/RSVP - allow all
        * caveat: ignore if entry already exists
        * caveat: if create upvote then delete corresponding downvote and vice versa
        * exception: cannot follow self
        * exception: cannot upvote/downvote post made by self
* Read
    * common
        * substitute in delete message if item has been deleted but not removed from the database
    * user (current user) - show all
        * addition: denormalized “balance” field
        * addition: denormalized “friend_count”
        * addition: denormalized “follower list” for all users unless hidden by privacy policy
        * addition: denormalized “following list”
    * user (other user) - hide all
        * exception: name
        * exception: create_time
        * addition: denormalized “follower list” for all users unless hidden by privacy policy
        * addition: denormalized “following list” for all users unless hidden by privacy policy
    * exchange - hide all:
        * exception: belongs to current user
    * transaction - show all:
        * exception: different user and hidden by privacy policy
        * addition: denormalized upvote count
    * nonprofit - show all
    * event/article - show all
        * addition: denormalized upvote count
    * comment - show all
        * addition: denormalized upvote count
        * addition: denormalized downvote count
* Update
    * common
        * only allow if active user's user_id is the same as the entity's user_id
    * user - forbid all
        * exception: settings
    * transaction - forbid all
        * exception: description
    * comment - forbid all
        * exception: description
        * exception: comment status — allows user to “remove” comment
* Delete
    * common
        * only allow if active user's user_id is the same as the entity's user_id
    * follow/upvote/downvote/RSVP - allow all

