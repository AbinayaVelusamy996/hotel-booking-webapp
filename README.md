# hotel-booking-webapp

Hotel Booking Web Application
🔹 Application Flow
1️⃣ Registration / Login (First Page)
Registration must collect the following mandatory details:
• Username
• Full Name
• Email ID
• Phone Number
• Password
• On successful registration, assign ₹10,000 wallet balance
• Login using username or email and password
• After login, display a welcome message
2️⃣ Dashboard (After Login)
Options available:
• Book Hotel
• Booking History
• Customer Info
3️⃣ Book Hotel – Step 1 (Booking Details)
User selects booking details using calendar controls:
• Start Date (calendar picker)
• End Date (calendar picker)
• Number of guests
• Click Next
4️⃣ Book Hotel – Step 2 (Hotel Selection)
• Display exactly 6 hotels with image, location, and price
• Confirm booking
👉 If wallet balance is insufficient, show:
“You don’t have sufficient balance to book this hotel.”
5️⃣ Booking History Page
• Show all bookings with:
Hotel name
Start & end dates
Guests
Total booking amount
Balance after booking
• If no bookings:
“No booking history found.”
6️⃣ Customer Info Page
• Display:
Username
Full name
Email
Phone number
Total bookings
Current wallet balance
• Add Balance Feature:
Amount input
Add Balance button
Amount added to existing balance
Updated balance shown immediately
💰 Business Rules
• Initial wallet balance: ₹10,000 per user
• Booking amount deducted after confirmation
• Wallet balance validation required before booking
• Balance updates must reflect across all pages
🧰 Tech Stack
• Python
• Flask / Django
• HTML, Bootstrap, JavaScript
• SQLite / MySQL
