# General information

The API endpoints run under ../SmartSocial/api/{module}/{specific endpoint}
Every module has a utility GET request that returns "Pong!" to check for availability. Just remove the endpoint part of the url.

# Group Endpoints
> ../group/..

* getGroupByName/{name}

* getGroupByID/{ID}

* getAllGroups

* createGroup

> Takes a Group JSON as Input

* deleteGroup/{ID}

# Profile settings Endpoints
> ../profilesettings/..

* getSettings/{ID}
* setSettings/{ID}
* getVisiblity/{ID}
* setVisiblity/{ID}

# Quest endpoints
> ../quests/..

* getAll
> Returns all Quests
* getByID/{id}
* getUserQuests/{id}
> Return alls quests a user currently has
* giveQuest
> Takes a UserQuest Object JSON
* removeQuest

# Achievement endpoints
> ../achievements/..

* getAllAchievements
* getById/{id}
* getByName/{name}

# Leaderboard endpoints
> ../leaderboard/..

* getList/{length}
> Sorted by KM as of default
* getListByQuests/{length}