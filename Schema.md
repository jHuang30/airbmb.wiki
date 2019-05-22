schema: 

Users:
email, fname, lname, sessiont_token, password_digest, timestamps
session_token, email, username, unique - true


spots:
Title, host_id, price, lat, long, description, address, num_bedrooms, num_beds, num_guest, type
Address, -unique true
Host_id 

Bookings:
spot_id, owner_id, guest_id, num_guest, start_date, end_date
guest_id, owner_id, spot_id 


Users 
| column-name  | data type      | detail        |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |

Reviews:
spot_id, user_id, body, rating, 