It's a known issue that working with time has always been a difficult task. Here are a few examples showing why.
Question: how many minutes between 2am and 3 am? The general answer is 60. However we have a few special cases when we switch to/from daylight saving preferences. it might be 180 minutes or 0 minutes whereas such time as 2:30am doesn't exit at all.
Long story short: you need to pay maximum attention when working with time.
Let's look at java.time classes:
Instant - shows an exact moment in time and is agnostic of time zones (always in UTC).
ZonedDateTime - shows an exact moment in time and is aware of time zones. Ex 1987-04-21 10:30 in Montreal time zone. We will consider time zones deeply later.
LocalDateTime - just shows a date and a time without any time zone. As moment in time it doesn't have any information because just knowing a date and a time is not enough to refer a point on the timeline. And it's a mistake to rely on the word "local" as part of the class name. It does not hold any time zone information nor assume one. Even when in a real life someone says at 10:30 we assume it happens in our time zone. Even it is not clear we ask question about the time zone. So threat LocalDateTime carefully.

now about ZonedDateTime. Belonging of the instant to a time zone might be declared in two ways: by providing an offset and by providing time zone id.
1987-01-21 10:30 +3:00
1987-01-21 10:30[Europe/Saratov]
Two dates above refer to the same moment on the timeline but in a different way. The first option just provides us an offset (which is 3 hours ahead) from UTC and has no information about the actual timezone. The second option provides us information about the time zone hence we know its offset (3 hours ahead). Effectively there is no difference but it's only on first glance.
The choice of the date 1987-04-21 is not random. it's a good example to show you the difference. in 1987 the offset for Europe/Saratov was 3 hours ahead in winter and 4 hours ahead in summer. Nowadays it is always 4 hours ahead. Hence if we refer back 1987 assuming the current timezone offset we would calculate a wrong moment on the timeline because we would be operating 4h offset whereas it is supposed to be only 3.
The time zone holds all information about daylight saving and all the history of offset changes.

Now go my thoughts about what kind of time to use.
If we want to track some abstract events without any relation to a geographical position it is better to use Instant or ZonedDateTime set to UTC. ZonedDateTime set to any time zone different from UTC but indicated as an offset is also might be considered as ZonedDateTime in UTC as it doesn't bring any additional info. A good example of it - event logs in the backend. They might be stored as Instant in UTC and then shown to an operator either in UTC either in his machine time preferences.

On the other hand any real life events should be kept as ZonedDateTime with zone id and not offset. Because as in the example above (1987-01-21 10:30 +3:00) a date with UTC offset only might refer to different points on the timeline depending on the resolving context. The vice versa approach is fair as well. If we book an appointment to 2021-07-01 at 12:00pm (summer time) in Montreal and the date when the booking occured is 2021-01-01 (winter time) we lose accuracy if we rely only on the offset. 12:00pm is 17:00pm UTC (-5:00) during the winter time. So if we store in the database such date 2021-07-01 17:00 UTC. The booking will actually occur at 13:00pm because during the summer time the offset is -4:00. So for real time events it's better to store them as time in a specific time zone. Again, a time zone offset is not enough. We need time zone id.

Java time out of box library is able to handle Zoned time with real time zones. However I don't know databases which are able to do such thing. For example postgres which has a data type timestamp with timezone doesn't actually keep the time zone. It keeps only offset which is not enough. So the only way to track real life events is to introduce an additional column with time zone id.

Find more information here: https://stackoverflow.com/questions/36563191/postgres-utc-to-java-zoneddatetime