#Get
##/

##/signin
### Input


##/user
### Input
In url send user="soundcloud_id value"
### Output
Return user's profile information

##/search
### Input
In url send instrument="integer" & start="dateTime & end="dateTime"
### Output
(Not yet confirmed)
Likely an array of objects that fulfill the search parameters

##/avail
### Input
In url send user="soundcloud_id value"
### Output
Return array of availabilities of the specific user

#Post
##/signup
### Input
In req.body: {user:{firstname: string, lastname: string, email: string, instrument: string}}

##/avail


#Put
##/user

##/avail


#Delete
##/logout
