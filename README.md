# ghost_dealership

ghost_dealerships Setup Guide
Install ghost_dealerships in about five minutes, then build your dealerships and add cars from inside the city. No config files to edit.

Requirements
You need a FiveM server with these installed and running:

ox_lib and oxmysql
QBCore, Qbox or ESX (detected automatically)
A MySQL or MariaDB database connected through oxmysql
OneSync enabled
Install
Unzip the download and put the ghost_dealerships folder inside your server's resources folder.
Open server.cfg and add it after ox_lib, oxmysql and your framework:
ensure ox_lib
ensure oxmysql
ensure qb-core        # or qbx_core / es_extended
ensure ghost_dealerships
Give yourself admin access. Add this line to server.cfg, or skip it if your framework admin group already works:
add_ace group.admin dealership.admin allow
Open client/hooks.lua and connect your vehicle key and fuel scripts. Skip this if you don't use them.
Restart the server. The database tables are created automatically the first time it starts.
Join the server and type /dealershipadmin in chat. The admin panel opens, which confirms the install worked.
Build a dealership in the city
Everything is placed while you stand in the city. Nothing is edited in files.

Type /dealershipadmin and click + New.
Enter a name and choose a type:
Public: unlimited stock at the listed price.
Player-owned: you set a purchase price and a player runs it.
Job-run: staff are a framework job, with boss and manager grades.
For each location below, click Set at my position. The panel hides, you walk or drive to the spot, then press ENTER to confirm or BACKSPACE to cancel.
Choose the map blip and test drive options, then click Save. The dealership is live for everyone straight away. No restart.
Location

What it is for

Showroom

Where players press E to open the dealership

Management desk

Owner and staff desk (player-owned and job-run only)

Preview car position

Where the showroom camera shows the car

Delivery spawn points

Where bought cars appear (up to 12). Set at least one

Test drive start and return

Where test drives begin and end

Display slots

Cars shown on the showroom floor (up to 12)

Use the teleport button next to any saved point to jump back and check it.

Add cars by spawn code
You only need the spawn code. The name and category are read from the game.

In /dealershipadmin, click + Add vehicles.
Type one or more spawn codes, separated by spaces, commas or new lines.
Tick the dealerships that should sell them, or choose All.
Optionally set a price. If you leave it empty, new cars use the default price and cars already in a dealership keep theirs.
Click add. Invalid codes are listed so you can fix them.
To change a car afterwards, open the dealership and go to its Vehicles tab:

Edit the name, category or price and press Save. Each dealership keeps its own name and price for the same car.
Adjust prices % raises or lowers every car in that dealership at once. Type a filter first to change only matching cars.
Click × to remove a car. Any stock of it is removed too.
Add-on cars are only recognised while their vehicle resource is running, so start it before adding them. Player-owned and job-run dealerships only list cars that have been ordered into their stock.

Global settings
Open /dealershipadmin and click Global settings at the top of the left list. Changes apply to all players immediately and are saved in the database.

Group

Examples

General

Currency symbol, speed unit, sales tax, plate format, Discord webhook

Interaction

Press-E text or ox_target, interaction key, use distance

Delivery

Seconds between buying a car and receiving it. 0 means instant

Player-run dealerships

Wholesale cost, stock order delivery time, price limits, employees, commission

Finance

On or off, down payment range, terms, interest, missed payments before repossession

Test drive

Duration, maximum distance, fee, private routing bucket

Sell back

On or off, offer percent

Changed fields are highlighted and show their default with a one-click reset. Reset everything to defaults restores the original values.

How players use a dealership
Go to the dealership marker on the map and press E (or use the target eye if your server uses ox_target).
Browse the list. Use the search box and category buttons to filter.
Click a car to see it in the 3D preview. Drag to rotate and scroll to zoom. Performance bars and prices show on the right.
Pick a colour.
Choose how to pay: cash, bank or finance. For finance, set the down payment and the number of payments.
Press Buy. The car is delivered to the dealership's spawn point, after the delivery time if the server sets one.
Want to try first? Press Test drive. It is timed and the car returns automatically.
After buying:

Type /carpayments to pay a finance loan early or pay it off. Missed payments can lead to repossession.
Use Sell back in the showroom to sell a car to the dealership, if the server allows it.
Owners and staff
Giving someone a player-owned dealership

In /dealershipadmin, open the dealership and use the owner section to set the owner by server ID, or clear it.
Or run /dealershipowner dealership_id server_id from the console or as an admin. Leave out the server ID to clear the owner.
Players can also buy it themselves at the desk if it is for sale.
Running the business

Owners and staff go to the management desk and press E. From there they can:

Check funds and sales history, including 7-day stats
Set retail prices and discounts for cars in stock
Order more cars from wholesale (they arrive after the stock order delivery time)
Hire staff, set roles and commission
Choose which cars appear on the showroom floor
Sell the business
Staff can sell to a nearby customer, who has to accept. The salesperson earns commission. For job-run dealerships, anyone with the dealership's job and a high enough grade gets the matching access.
