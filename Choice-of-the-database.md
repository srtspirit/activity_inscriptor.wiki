Question: go to SQL or noSQL?
Requirements for the db:
1) parameters of each task are schemaless
2) each task has an owner or tenant. So this field must be indexable
3) task table (or document) must have temporal fields. The idea is to have two temporal fields: startTime which is an exact date and time when the task should be executed; the second field is duration required for the task to warm up. Hence the database must be able to execute select queries of type "WHERE startTime - warmUpDuration >= now". Additional requirement is that startTime should be timezoned. The reason is that the application will be working with dates in future and work with no time zone will be a problem. For example we all dates in UTC format and we know that we need to subtract or add a certain amount of hours to the stored UTC time in order to get the user's local time. However the amount of hours today might be different from the amount that we need to add tomorrow because of the daylight settings. So for the future dates it is preferably to use time zoned dates.
4) the DB must provide a lock mechanism for the following use case. Get all tasks ready for execution, then change their status from "SCHEDULED" to "RUNNING". It's a very important step as changing the status will prevent other instances from fetching and executing this task. So before set the status to "RUNNING" the service needs to make sure that first it has not been done by other instance; second that nothing can change the status between such verification and changing status (lock) and third - throw exception if the status has been set by someone else. So this is a brief description of what kind of atomicity and lock mechanism I am looking for.

DBMS to consider:
* MongoDB - fails the third point. It has no duration type. This can be work around by storing warmUpDuration in milliseconds as long. But no zoned times unfortunately.
* Postres - good for all conditions. Even for the first one yet it's a SQL database. It has special json/bson data type.

The requirements are not big I think the database should be chosen based on the performance impact. Lesser size, lesser cpu consumption etc. Off course with the requirements meet.
