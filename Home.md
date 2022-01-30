Mockups Miro Board:
* https://miro.com/app/board/uXjVOR9YzIQ=/

# Features

## Events

Events are streams that need stuff. So they have the following attributes:
1. eventId - unique id
1. eventOwnerId - user id who created the event
1. name - events name
1. postedDateUTC - when the event was posted
1. execDateUTC - date when the event happens
1. (optional) closeDateUTC - date when no more people can assign to the event (if optional, execDateUTC == closeDateUTC)
1. game - which game will be played
1. description - a description what is needed
1. list of stuff - stuff that is needed, minimum and dream amount of people can be specified, if minimun is reached, then the event is marked as ready

## Stuff

Stuff is an object that represents people that help in a stream. Stuff is defined by users that have the corresponding role

## Assign request
Request to be assigned to an event

1. eventId - event the user want to be assigned to
1. userId - own userId
1. stuffRole - role that the user want to be

## Roles

1. User
1. Anynom

## User Tags
1. Admin
1. Caster
1. Moderators
1. technician
1. social media
1. chat moderator
1. helping hand


### Admin
Admins can...
1. Assign rights to other users
1. All other rights from users and anonymous

### User
User roles can...
1. See all events, including unpublished
1. Apply themself for events with one of there roles
1. Can create events

### Anonymous
1. Can see the upcoming events that are published