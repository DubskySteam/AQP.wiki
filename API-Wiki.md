# General information

The API endpoints run under ../SmartSocial/api/{module}/{specific endpoint}
Every module has a utility GET request that returns "Pong!" to check for availability. Just remove the endpoint part of the url.

# Group Endpoints

* getGroupByName/{name}

* getGroupByID/{ID}

* getAllGroups

* createGroup

> Takes a Group JSON as Input

* deleteGroup/{ID}

# Profile settings Endpoints

* getSettings/{ID}
* setSettings/{ID}
* getVisiblity/{ID}
* setVisiblity/{ID}

# Quest endpoints

# Achievement endpoints

# Leaderboard endpoints

* getList/{length}
> Sorted by KM as of default
* getSortedByQuests