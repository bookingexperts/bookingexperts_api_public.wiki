# What is iCalendar

iCalendar is a computer file format which allows Internet users to send meeting requests and tasks to other Internet users by sharing or sending files in this format through various methods. The files usually have an extension of .ics. With supporting software, such as an email reader or calendar application, recipients of an iCalendar data file can respond to the sender easily or counter-propose another meeting date/time. The file format is specified in a proposed internet standard ([RFC 5545](https://tools.ietf.org/html/rfc5545)) for calendar data exchange. More use friendly documentation can be found on [iCalendar.org](https://icalendar.org/RFC-Specifications/iCalendar-RFC-5545/).

## iCal == iCalendar?

The iCalendar open standard should not be confused with iCal, the former name for the commercial product "Calendar" developed by Apple Computer. Still... many companies use iCal while they mean iCalendar.

## Example

```
BEGIN:VCALENDAR
VERSION:2.0
PRODID:icalendar-ruby
CALSCALE:GREGORIAN
BEGIN:VEVENT
DTSTAMP:20171027T132527Z
UID:maintenanceagendaperiod-7929007-306@bookingexperts.nl
DTSTART;VALUE=DATE:20171218
DTEND;VALUE=DATE:20171221
SUMMARY:Test
END:VEVENT
BEGIN:VEVENT
DTSTAMP:20171027T132527Z
UID:frontofficereservation-972396-306@bookingexperts.nl
DTSTART;VALUE=DATE:20171013
DTEND;VALUE=DATE:20171027
SUMMARY:B306972396 Ruud Seydel
END:VEVENT
BEGIN:VEVENT
DTSTAMP:20171027T132527Z
UID:backofficereservation-972410-306@bookingexperts.nl
DTSTART;VALUE=DATE:20170915
DTEND;VALUE=DATE:20170922
SUMMARY:B306972410 Twan Seydel
END:VEVENT
BEGIN:VEVENT
DTSTAMP:20171027T132527Z
UID:backofficereservation-984021-306@bookingexperts.nl
DTSTART;VALUE=DATE:20171106
DTEND;VALUE=DATE:20171113
SUMMARY:B306984021 Ruud Seydel
END:VEVENT
END:VCALENDAR
```

## Application in reservation systems

Lately it seems that iCalendar is becoming the standard for describing the availability of accommodations.
Popular online tour operators like [AirBnB](https://www.airbnb.com/help/article/99/how-do-i-sync-my-airbnb-calendar-with-another-calendar), [Booking.com](https://partnerhelp.booking.com/hc/en-gb/articles/115005213509-How-to-export-or-import-a-calendar), [Flipkey](https://helpcenter.flipkey.com/articles/FAQ/noc-How-does-calendar-sync-work), [HomeAway](https://help.homeaway.com/articles/How-do-I-import-my-iCal-or-Google-calendar) are supporting import / export of calenders in the iCalendar format.

## Different kind of conventions

Not every party uses the same conventions. This can lead to surprises integrating with the different online tour operators. So far we discovered several properties of the iCal feed that differ from party to party:

### 1. Domain UIDs

Domain UIDs are used to tell other consuming clients that this particular event was created by domain XYZ.com.
See the example below. The `@bookingexperts.nl` part tells others that Booking Experts created this event.

```
BEGIN:VEVENT
DTSTAMP:20171027T132527Z
UID:backofficereservation-984021-306@bookingexperts.nl
DTSTART;VALUE=DATE:20171106
DTEND;VALUE=DATE:20171113
SUMMARY:B306984021 Ruud Seydel
END:VEVENT
```

### 2. Stable UIDs

Some parties have stable UIDs while others differ.
Mostly this means that the part before `@bookingexperts.nl` can differ between request.
In this case we are talking about `backofficereservation-984021-306`

### 3. Dates

Some use dates to describe the start and end of an event while others use a timestamp.

With date:

```
DTSTART;VALUE=DATE:20171106
DTEND;VALUE=DATE:20171113
```

With time

```
DTSTART;TZID=Europe/Amsterdam:20180622T140000
DTEND;TZID=Europe/Amsterdam:20180928T100000
```

## Preferred way

It seems desirable to have:

1. Domain UIDs - Because this will tell all clients who is responsible for which event
2. Stable UIDs - Because this will make it easier for clients to keep track of which event they already imported before
3. Dates - Because this is how accommodations are booked on Booking.com, AirBnB, Booking Experts etc. Guests book from day to day.

## Conventions by party

| Party                  | Domain UIDs | Stable UIDs  | Dates | Blocking mode                        |
| ------                 | ---------   | ------------ | ----- | --------                             |
| Booking Experts        | ✔           | ✔            | ✔     | Day of arrival till day of departure |
| AirBnB                 | ✔           | ✘            | ✔     | Day of arrival till day of departure |
| Wimdu                  | ✘           | ✘            | ✔     | Day of arrival till day of departure             |
| Uwboeking              | ✘           | ✘            | ✘     | 00:00 day of arrival till 00:00 departure        |
| 123Boeken              | ✘           | ✔            | ✘     | 14:00 day of arrival till 10:00 day of departure |



