_Work in progress... Reviewing Postmill object models as starting point_

† - Not implemented

‡ - In-process

----

  
  * Global
    * Bans
    * Themes
      * Create
      * Save
      * Edit
      * Delete
    * Wiki
      * Page
        * Create
        * Save
        * Edit
        * Delete
        * Revision history
  * Forum
    * Title
      * Edit
      * Save
    * Description
      * Edit
      * Save
    * Sidebar
      * Edit
      * Save
    * Log
      * Entry
        * Ban
        * Comment deletion
        * Submission deletion
        * Submission lock
        * Submission unlock
    * Subscription
      * Subscribe
      * Unsubscribe
    * Submissions
    * Featured?
    * Theme
    * Bans
    * Wiki†
      * Page†
        * Create†
        * Save†
        * Edit†
        * Delete†
        * Revision history†
    * Webhook
  * Submission
    * Initiate
    * Save
    * Edit
    * Delete
    * Reply
    * Report
    * Permalink
    * Image (open graph image scrape)
    * Flair†
      * Add†
      * Edit†
      * Remove†
    * Voting
      * Upvote
      * Downvote
    * Lock
      * Lock
      * Unlock
    * Sticky
      * Sticky
      * Unsticky
    * Distinguish†
      * Admin distinguish†
      * Admin undistinguish†
      * Moderator distinguish†
      * Moderator undistinguish†
  * Comment
    * Create
    * Save
    * Edit
    * Delete
    * Delete with replies (?)
    * Reply
    * Report
    * Permalink
    * Role
      * Admin
      * Moderator
      * None
    * Flair†
      * Add flair†
      * Modify flair†
      * Remove flair†
    * Voting
      * Upvote
      * Downvote
    * Sticky
      * Sticky
      * Unsticky
    * Distinguish
      * Admin distinguish†
      * Admin undistinguish†
      * Moderator distinguish†
      * Moderator undistinguish†
  * Message
    * Create
    * Save
    * Reply
    * Report
  * Admin (inherits moderator/user)
    * Bans
      * Ban user
      * Rescind user ban
      * IP ban user
      * Rescind IP ban user
    * Submissions
      * Approve‡
      * Remove‡
    * Comments
      * Approve‡
      * Remove‡
    * User Flair†
      * Add user flair†
      * Modify user flair†
      * Remove user flair†
    * Forum
      * Create
      * Save
      * Modify
      * Delete
      * Moderators
        * Add
        * Remove
    * Announcement
      * Create
      * Save
      * Edit
      * Delete
  * Moderator (inherits user)
    * Bans
      * Ban user
      * Rescind user ban
    * Flagging (?)
      * Flag user
      * Unflag user
    * Queue‡
      * View blacklisted†
      * View reported‡
      * View spam†
      * Submissions
        * Approve‡
        * Remove‡
      * Comments
        * Approve‡
        * Remove‡
  * User
    * Session
      * Log in
      * Log out
      * Change password
      * Recover password
    * Settings
      * Language?
      * Front page
      * Open links in new tab
      * Auto-fetch submission titles
      * Preferred theme
      * Night mode
      * Show custom stylesheets
    * Profile
      * Biography
        * Edit
        * Save
      * History overview
      * Submission overview
      * Comment overview
    * Messages
      * Overview
      * View message chain
      * Reply
    * Block
      * Block
      * Unblock
    * Notifications
      * Show notifications
      * Clear notifications
    * Inbox
      * View messages
      * View mentions
      * View submission replies
      * View comment replies