# QUEUE

**Online booking for small businesses.** Customers find a barbershop, gym or
restaurant, pick a service and an open time, and book it online - no phone
calls. Business owners manage their schedule, services and hours, and an
admin approves new businesses.

Built as the group project for CIS 444 Web Programming (Fall 2026).

## Team
- Joshua Clemens
- Robert Dollete
- Ethan Delacruz
- Chima Ohaechesi

## Built with
HTML, CSS, JavaScript, PHP, MySQL (run locally with MAMP)

## Pages
| Page | Who uses it | What it does |
|------|-------------|--------------|
| Home | Everyone | Search and list businesses |
| Log In / Sign Up | Everyone | Customer or business owner accounts |
| Book | Customer | Pick a service, date and open time |
| My Bookings | Customer | See, change or cancel bookings |
| Business Dashboard | Owner | Today's schedule, services and hours |
| Admin Panel | Admin | Approve businesses, manage users |

## Database
5 tables: `users`, `businesses`, `services`, `business_hours`, `appointments`.
The full script with sample data is in [`database/queue_db.sql`](database/queue_db.sql).

## Run it locally
1. Install [MAMP](https://www.mamp.info) (free) and click **Start**.
   Wait until Apache and MySQL are both running.
2. Copy this project folder into MAMP's `htdocs` folder
   (on a Mac: `/Applications/MAMP/htdocs/`).
3. Open phpMyAdmin (http://localhost:8888/phpMyAdmin5/ or MAMP -> WebStart -> Tools -> phpMyAdmin),
   click the **Import** tab, choose `database/queue_db.sql` and click **Import**.
   This creates the `queue_db` database with sample data (13 queries).
4. Open the site at `http://localhost:8888/<folder name>/`, using the name of the folder you copied:
   - `http://localhost:8888/CIS444-2026-fall-team-10/` if you cloned the repo
   - `http://localhost:8888/CIS444-2026-fall-team-10-main/` if you downloaded the ZIP from GitHub

Database settings are in `php/config.php` (MAMP defaults: host `localhost`,
user `root`, password `root`, database `queue_db`).
To reset all data back to the sample data, import `database/queue_db.sql` again.

## Demo logins
Every sample account uses the password **`queue1234`**.

| Role | Email | What to try |
|------|-------|-------------|
| Customer | josh@email.com | Book a service, see it in My Bookings, cancel it |
| Business owner | robert@fadeco.com | Accept / decline / complete bookings, add a service, save hours |
| Business owner (pending) | chima@fitzone.com | Business waits for admin approval |
| Admin | admin@queue.com | Approve FitZone Gym, suspend / restore users |

You can also sign up a new customer or owner. A new owner sets up their
business, and it shows on Home after the admin approves it.

## How to test
Tip: use a normal window, a private/incognito window and a second browser,
so you can be logged in as three users at once.

1. **Guest:** Home shows only Fade Co. Barbershop (FitZone Gym is still pending).
   Type "fade" in the search box to filter the list.
2. **Customer** (josh@email.com): Fade Co. -> View and Book -> pick a service,
   a date and a time -> Confirm Booking. My Bookings shows it as **Pending**.
3. **Owner** (robert@fadeco.com): the Dashboard lists the new booking.
   Click **Accept** -> it becomes **Accepted**. Try Add Service and Save Hours.
4. **Customer:** refresh My Bookings -> the booking now says **Accepted**. Try Cancel.
5. **Admin** (admin@queue.com): Approve **FitZone Gym** -> it now appears on Home.
   Suspend a user -> that user can no longer log in. Restore them.
6. **Security:** while logged in as a customer, open `owner.php` or `admin.php`
   -> you are sent to the login page.

## Status
- [x] Plan, wireframes and page design
- [x] Web pages (HTML, CSS, JavaScript)
- [x] Database design and SQL
- [x] Connect pages to the database (PHP + sessions)
- [ ] Final presentation
