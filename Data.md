# User
* user ID
* password
* email
* first name?
* last name?
* template ID

# Listing
* Listing ID
* User ID
* JSON for the listing:

{
{section: appliances, appliance_list: [{name: "fridge", value: true}, {name: "stove", value: false}, {name: "oven", value: true}, {name: deleted_box, value: true}]}
}

# Templates
* Template ID
* JSON for the template:

{
{section: appliances, appliance_list: {type: checkbox, boxes: ["fridge", "stove", "oven", "R2D2"]}, notes: },
{section: appliances, checklist: {name: appliance_list, value: [fridge, stove, oven]}, text: "Notes"},
{section: utilities, numeric: "Water", numeric: "Electricity"}
}

