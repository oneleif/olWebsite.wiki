# Routes
/Blogs/blog-id

# Authentication
* google
* github

# Data Types
## User
* First name: String
* Last name: String
* email address: String
* discord username: String
* github username: String
* tags for languages, platforms, etc. : [String] (have some presets, or let them use custom ones)
* profile picture: Image
* bio: String
* links: [String] (linkedin, github, etc)
* location/address: String (used for the team map), optional

## Post
* title: String
* description: String
* Last modified date: Timestamp
* Created date: Timestamp
* Author: User
* Tags: [String]
* URL: String
* Content: MarkdownString
* PostType : Enum (Post, DevDog, ActiveProject, UserProfile)