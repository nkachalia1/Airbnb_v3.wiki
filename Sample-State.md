
```json
{
  "entities": {
    "listings": {
      "1": {
        "id": 1,
        "title": "New York Hotel",
        "description": "lovely hotel",
        "price": 500,
        "capacity": 10,
        "beds": 5,
        "bath": 3,
        "lat": 0.0,
        "lng": 0.0
      },
      "2": {
        "id": 2,
        "title": "San Francisco Hotel",
        "description": "nice cottage",
        "price": 300,
        "capacity": 5,
        "beds": 3,
        "bath": 2,
        "lat": 0.0,
        "lng": 0.0
      }
    },
    "users": {
      "11": {
        "id": 11,
        "username": "blue_macaw",
        "email": "abc@xyz.com",
        "password_digest": "a1b@c",
        "session_token": "d#e$f",
        "created_at": "mm/dd/yyyy",
        "updated_at": "mm/dd/yyyy"
      }
    },
    "bookings": {
      "1": {
        "id": 1,
        "owner_id": 2,
        "guest_id": 1,
        "price": 100,
        "check_in_date": "mm/dd/yyyy",
        "check_out_date": "mm/dd/yyyy",
        "created_at": "mm/dd/yyyy",
        "updated_at": "mm/dd/yyyy"
      }
    },
    "reviews": {
      "id": 1,
      "owner_id": 2,
      "description": "this place is great",
      "created_at": "mm/dd/yyyy",
      "updated_at": "mm/dd/yyyy"
    },
    "errors": {
      "login": ["Incorrect username/password combination"]
    },
    "session": {
      "currentUserId": 25
    }
  }
}
