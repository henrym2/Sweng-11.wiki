### Submitting a vote:
Route: `/vote`

Request Type: `POST`

Data format:

```
{
    "submitter": <string>,
    "vote": <decimal>
}
```

### Sending sensor data:
Route: `/sensorSubmit`

Request Type: `POST`

Data format:

```
{
    "id": <int>,
    "location": <string>,    // The sensor's desk number
    "temperature": <decimal>,
    "time": <string>
}
```