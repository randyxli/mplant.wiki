## Spreadsheet view
* method to get all listings for a user: GET /listing/all; user_id
* create a new listing: POST /listing/create; user_id, JSON for listing
* delete listing: DELETE /listing/[id]/delete; user_id
* modify listing: PUT /listing/[id]/edit; user_id, JSON for listing

## Templates
* retrieving a user's template: GET /template/[id]; user_id
* modifying a user's template: PUT /template/[id]; JSON for template
* no deletions or creations permitted

## User
* create new user (should create default template): POST /user/create; email, password, first name, last name 
* modify user: PUT /user/[id]/edit; password, first name, last name
* delete user: DELETE /user/[id]/delete

## Import tool
POST listing/create?title=mytitle&rent=myrent