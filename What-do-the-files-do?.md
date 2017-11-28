A quick guide to what files do what. Note that as refactoring occurs, this will need to be changed.

Root folder:
* index.php - principle processor of routes to everything web-facing, virtually every link and page handled by StoryBB directs to this point to bootstrap the platform and dispatch to a route processor
* cron.php - a simplistic queue processor that handles background tasks, e.g. once a post is made, a task is added to the background to process notifications without impacting the return-to-user response
* subscriptions.php - handler for PayPal IPN messages for paid subscriptions
* proxy.php - an image proxy to serve images over HTTPS if they weren't originally HTTPS
* SSI.php - a partial bootstrap for the platform, designed for integrating into other pages outside of StoryBB, e.g. standalone pages that want to verify being logged into the forum

Sources:
* Admin-Chars.php - route handlers for some of the character-specific stuff in the admin panel, e.g. viewing/approving unapproved character sheet bios, creating/managing templates for character sheet bios
* Admin.php - principle routing point for the admin panel; index.php?action=admin dispatches to here and here works out which file/function to dispatch to for handling the actual admin panel functionality
* Attachments.php - some processing for attachments, didn't exist until a couple of years ago and can't easily be proven to actually do anything, but the amount of work on it suggests it does _something_
* BoardIndex.php - the route handler for the default front page
* Class-BrowserDetect.php - a class for sniffing the user agent and setting some variables based on the current browser
* Class-Graphics.php - some functionality for making GIF files (e.g. for CAPTCHA) when the stock GD library doesn't offer it (due to the LZW patent, should be a historical footnote but need to check hosting support)
* Class-Package.php - an XML parsing class for when the system doesn't offer XML parsing (we should convert those uses to JSON), and an FTP connection library
* Class-TOTP.php - processing functionality for 2FA
* DbExtra-mysql.php - subsidiary DBAL functionality for MySQL: abstractions for getting a list of tables, backups, DB cleanups
* DbExtra-postgresql.php - ditto for PostgreSQL
* DbPackages-mysql.php - subsidiary DBAL functionality for MySQL: things addons would typically need to do, table creation, adding/removing columns/indexes
* DbPackages-postgresql.php - ditto for PostgreSQL
* DbSearch-mysql.php - subsidiary DBAL functionality for MySQL: search functionality
* DbSearch-postgresql.php - ditto for PostgreSQL
* Display.php - principle route handler for displaying a thread (and legacy code for showing its attachments)
* Drafts.php - loading and saving drafts for posts and PMs
* Errors.php - contains the error handler which receives all errors from PHP, also contains the handlers for cases where the page needs to abort and display an error message for whatever reason
* Groups.php - displays the list of groups and their members, and can also add members to groups
* Help.php - contains the routes for the help page (which is mostly useless), the terms & rules page and the handler for the help popup whenever there's a (?) icon
* Likes.php - a route handler class for processing likes (likes are not necessarily tied to just messages; they can be attached to anything in theory)
* Load.php - loaded every page, this contains subroutines for most of the common data-fetching operations: fetch the core settings, fetching database settings, fetching (and pushing) cache data, loading the current user (and permissions), loading user data in general (including custom fields), loading the current board (and permissions), loading the current theme, adding CSS/JS files to the current page, loading language files, but there's also other oddities like it containing the text censor routine
* Logging.php - handles logging of data - updating the users online log, adding to moderation/administration logs, updates the daily stats on the forum
* LogInOut.php - route handler for users logging in and out
* ManageAttachments.php - route handlers for the attachments and avatars configuration area in the admin panel
* ManageBans.php - route handlers for the bans area in the admin panel
* ManageBoards.php - route handlers for the boards and categories area in the admin panel
* ManageErrors.php - viewing the error log, cleaning the error log, viewing the contents of a file identified by the error log
* ManageLanguages.php
* ManageMail.php
* ManageMaintenance.php
* ManageMembergroups.php
* ManageMembers.php
* ManageNews.php
* ManagePaid.php
* ManagePermissions.php
* ManagePosts.php
* ManageRegistration.php
* ManageScheduledTasks.php - route handler from Admin for showing all the scheduled tasks configured in the system and adjusting the schedules, plus showing the log of completed tasks
* ManageSearch.php - route handler from Admin for configuring what type of backend is used for searching posts
* ManageSearchEngines.php - route handler from Admin for the manage search engines area (being able to configure which bots are detected, as well as seeing the logs for this
* ManageServer.php - route handler from Admin for the server settings pages that generally need to write to Settings.php
* ManageSettings.php - route handler from Admin for most generic settings pages
* ManageSmileys.php - route handler from Admin for managing smiley sets, adding smileys and managing the icons that can be assigned to messages
* Memberlist.php - route handler for displaying the member list and searching the memberlist
* Mentions.php - a class for processing @ mentions in messages and identifying who should be notified, if anyone
* MessageIndex.php - route handler for the list of topics in a board
* ModerationCenter.php - route handler for displaying the moderation center, taking notes for the moderators, as well as being able to close some moderation reports
* Modlog.php - displays and/or cleans the administration and moderation logs
* MoveTopic.php - route handler for moving topics between boards
* News.php - route handler for the various kinds of RSS/Atom feeds
* Notify.php - route handler for certain kinds of board/topic notification options (may be legacy now?)
* PersonalMessage.php - route handler for sending and receiving (and configuring) personal messages
* Poll.php - route handler for voting in polls, locking voting and editing polls
* Post.php - route handler for full reply, receiving posts (regardless of whether new topic or not), for announcing topics (sending an email out to everyone on topic being made) and handling requesting quotes and inline editing of posts
* PostModeration.php
* Profile-Actions.php
* Profile-Chars.php
* Profile-Modify.php
* Profile-View.php
* Profile.php
* QueryString.php
* Recent.php
* Register.php - route handler for registration, including showing the user agreement plus the main registration form, plus the route handler for displaying the form users need to print off and send in that is for COPPA compliance
* Reminder.php
* RemoveTopic.php
* RepairBoards.php
* ReportedContent.php
* Reports.php - route handler for users requesting reports plus the actual logic for generating reports
* ReportToMod.php
* ScheduledTasks.php - processor for the scheduled tasks themselves
* Search.php
* Security.php
* Session.php
* ShowAttachments.php
* SplitTopics.php
* Stats.php
* Subs-Admin.php
* Subs-Attachments.php
* Subs-Auth.php
* Subs-BoardIndex.php
* Subs-Boards.php
* Subs-Categories.php
* Subs-Charset.php
* Subs-Compat.php
* Subs-Db-mysql.php - main DBAL library for MySQL
* Subs-Db-postgresql.php - ditto for PostgreSQL
* Subs-Editor.php - contains the richtext editor widget, the CAPTCHA widget and bizarrely the entire handling (including route handler) for all the auto suggest widgets
* Subs-Graphics.php - helper functions for graphics tasks: downloading avatars, making thumbnails/resized images, doing the 'security' checking on uploaded images, generating the CAPTCHA image
* Subs-List.php - routine for creating generic lists of items without having to manually deal with things like pagination
* Subs-Membergroups.php
* Subs-Members.php
* Subs-Menu.php
* Subs-MessageIndex.php
* Subs-Notify.php
* Subs-Package.php
* Subs-Password.php
* Subs-Post.php
* Subs-Recent.php
* Subs-ReportedContent.php
* Subs-Sound.php - handler for creating a .wav file to be played as part of the CAPTCHA
* Subs-Themes.php - subsidiary functions for handling themes, loading an individual theme, loading all themes, handling new themes being added (will need a review and revamp)
* Subs.php - a dumping ground for routines that are used on "most pages" and the file is loaded every page, ranging from setting up the pagination widget to bbc parsing, to smiley parsing, updating user data, updating settings, comma and time formatting 
* Subscriptions-PayPal.php - library for processing payment notifications and updating paid subscriptions (in theory the API should accept other payment processors but it's somewhat flaky and designed for PayPal)
* Themes.php - route handler for theme configuration and administration as for historical reasons this isn't entirely bundled under the Admin route (including a theme picker made available to regular users, though this should be replaced as there is a per-character theme picker that looks nicer to use)
* Topic.php - route handler for making locking or stickying (pinning) topics as a moderation action
* ViewQuery.php - route handler for showing queries as part of the debug log
* Who.php - route handler for the who's online page, including listing what people are doing on the forum
* Xml.php - assorted route handlers for several AJAX tasks including fetching previews of things, the 'jump to' widget

Sources/tasks - all the files in Sources/tasks are 'background tasks'. They are all classes that are instanced by cron.php to run in a separate thread from anything user facing:
* ApprovePost-Notify.php - sending out alerts to moderators about a post they need to approve
* ApproveReply-Notify.php - sending out alerts to a topic creator when their topic is not approved but moderators have replied to it (e.g. to confirm what needs to be done)
* Birthday-Notify.php - sending out alerts/emails to people when it's their birthday
* Buddy-Notify.php - sending out alerts to people when they have been added as a buddy
* CreatePost-Notify.php - sending out alerts to people when a post is made, e.g. they're watching the topic and there's a new reply, watching the board and there's a new topic, also if they get quoted, if they get mentioned etc.
* GroupAct-Notify.php - sending out notifications to people if they requested access to a group and the request was actioned (so, notifying if approved or rejected)
* GroupReq-Notify.php - sending out notifications to group moderators about someone requesting access to a group
* Likes-Notify.php - sending out alerts to users whose content receives likes
* MemberReport-Notify.php - notify moderators when a user profile is reported (e.g. inappropriate avatar)
* MemberReportReply-Notify.php - notify moderators when a moderator replies to a user profile moderation report
* MsgReport-Notify.php - notify moderators when a message is reported
* MsgReportReply-Notify.php - notify moderators when a message that was reported gets a reply
* Register-Notify.php - notify moderators when a new account signs up
* UpdateTldRegex.php - update the regular expression used by the bbc parser to know what TLDs may legally be in a link

Sources/StoryBB - these are classes that are autoloaded on demand and have very specific tasks:
* Cache.php - the main methods by which caches can be accessed; the precise cache backend is ultimately determined by which class from StoryBB/Cache is loaded
* Template.php - the core of the bridge between StoryBB and LightnCandy
* * Template/Cache.php - the guts of how templates are stored and retrieved from cache for the template system
* * Template/Helper - all of the classes in here are groups of helper functions for the template system, each class has a `_list` method which identifies the helper names it defines by default and which functions they are. (These classes can and do contain other helpers that are not loaded by default but may be available for individual routes to add if needed)
* Helper/Mail.php - contains internal functions for sending mail out of the forum
* Helper/TLD.php - contains a class for updating the list of known TLDs to make automatic link detection work even on IDNs
* Search/ - contains the different classes that make up the possible backend options for searching, e.g. whether to not have any index and just do a `WHERE message LIKE '%search%'`, or whether it relies on a full text index in the DB, or a 'custom index' which is a poor man's replacement for something like Sphinx, one class per backend plus abstract and interface

Sources/ReCaptcha - third party library for ReCaptcha handling

Sources/minify - third party library for minification of CSS and JS