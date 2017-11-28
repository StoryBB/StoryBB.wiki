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
* ManageErrors.php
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
* ManageScheduledTasks.php
* ManageSearch.php
* ManageSearchEngines.php
* ManageServer.php
* ManageSettings.php
* ManageSmileys.php
* Memberlist.php
* Mentions.php
* MessageIndex.php
* ModerationCenter.php
* Modlog.php
* MoveTopic.php
* News.php
* Notify.php
* PersonalMessage.php
* Poll.php
* Post.php
* PostModeration.php
* Profile-Actions.php
* Profile-Chars.php
* Profile-Modify.php
* Profile-View.php
* Profile.php
* QueryString.php
* Recent.php
* Register.php
* Reminder.php
* RemoveTopic.php
* RepairBoards.php
* ReportedContent.php
* Reports.php
* ReportToMod.php
* ScheduledTasks.php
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
* Subs-Db-mysql.php
* Subs-Db-postgresql.php
* Subs-Editor.php
* Subs-Graphics.php
* Subs-List.php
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
* Subs-Sound.php
* Subs-Themes.php
* Subs.php
* Subscriptions-PayPal.php
* Themes.php
* Topic.php
* ViewQuery.php
* Who.php
* Xml.php