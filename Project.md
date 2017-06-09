**Description:** This Summer I 2017 session in Web Development we are being tasked with creating a project where we create a website and integrate some API to enhance it in some way. For my project I will be focusing my passion for sports and sports statistics into a handy website where users can access statistics to keep them informed, examine trends, compare players, or just learn more about the sport they love. For the purposes of this website I will limit the sports data to NBA data. Data will be accessible through a team, league, game, or player lens.

Users will be able to create an account where they can save some queries that they make in the data as well as make posts. In this way, the website will be geared not only towards searching, but also sharing. Accessing data and sharing in one place will make data-driven analysis even easier than it already is. The plan is that users can query for data on the same page that they are writing posts. Then they can copy over that data seamlessly into their post. Users can also interact with other users on this website. By "following" another user, the follower will be updated when the followee updates their personal blog. Comments are also enabled for these posts and there will be a section of displayed "top posts" where the most liked posts will be visible. I would love for this website to be a place where people can communally digest sports through data and share what they have learned with others.

**Problem Statement:** Online sports fans do not currently have a resource for statistical research and simultaneous posting.

**Solution:** This website will allow users to research and make informed opinions that they can post for any user or guest to see.

**Domain Objects:** Team - an NBA team, Player - an NBA player, Game - an NBA game between 2 teams, Post - a post created by a user for discussing the NBA, Comment - a reply to a Post, Tag - a categorization for a post

**Users:** Admin, Regular User

**Functionality**
* Admin: Delete Post, Ban User, Create Announcement
* Regular User: Create Post, Like Post, Search Team, Search Player, Search Game

**User Relations**
* Admin: Ban User, Create User, Update User
* Regular User: Follow User

**Object Relations**
* Admin: Post, Delete Post, Delete Comment
* Regular User: Post, Edit Post, Comment, Follow Team

* Post: Has zero-to-many comments, Has zero-to-many tags of a Team, Player, or Game
* Team: Has a list of Players and a list of Games
* Player: Has one team, and a list of Games
* Game: Has two teams and a list of Players
* Comment: Has a parent post and a list of zero-to-many Comments (replies)
* Tag: Has zero-to-many posts that Tag it, has one Team, Player, or Game
