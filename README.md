# Esn-sabre Bruno Collection

This collection mirrors the most frequently used direct esn-sabre HTTP/DAV calls from:

## Priority Requests

The first template set focuses on the request types that appear most often in the integration tests:

- `PUT /calendars/{{baseId}}/{{calendarId}}/{{eventUid}}.ics`
- `GET /calendars/{{baseId}}/{{calendarId}}/{{eventUid}}.ics`
- `REPORT /calendars/{{baseId}}/{{calendarId}}`
- `REPORT /calendars/{{baseId}}/{{calendarId}}.json`
- `POST /calendars/{{baseId}}/{{calendarId}}.json`
- `ACL /calendars/{{baseId}}/{{calendarId}}.json`
- `GET /calendars/{{baseId}}.json`
- `ITIP /calendars/{{baseId}}/{{calendarId}}/{{eventUid}}.ics`
- `PUT /addressbooks/{{baseId}}/{{addressBookId}}/{{vcardUid}}.vcf`
- `GET /addressbooks/{{baseId}}/{{addressBookId}}.json`
- `REPORT /addressbooks/{{baseId}}/{{addressBookId}}`
- `POST /addressbooks/{{baseId}}/{{addressBookId}}.json`
- `GET /addressbooks/{{baseId}}.json`
- `POST /addressbooks/{{domainId}}.json`
- `PUT /addressbooks/{{domainId}}/dab/{{vcardUid}}.vcf`

## Variables

Use `Local`, `Preprod`, or `Prod` and fill the non-secret values directly in the selected environment:

- `sabreURL`
- `adminUsername`
- `adminPassword`
- `userEmail`
- `baseId`
- `calendarId`
- `calendarName`
- `eventUid`
- `delegatedUserId`
- `delegatedUserEmail`
- `addressBookId`
- `addressBookName`
- `vcardUid`
- `domainId`
- `technicalToken`
- `reportStart`
- `reportEnd`
- `syncToken`

Most user-scoped requests use basic auth as:

```text
{{adminUsername}}&{{userEmail}}
```

Technical/domain requests use the `TwakeCalendarToken` header.

Passwords are read from local process environment variables, for example:

```text
{{process.env.ESN_SABRE_PREPROD_ADMIN_PASSWORD}}
```

The secret values should live outside this collection, such as in `~/.private_environment.sh`.
