\# 🅿️ ParkShare Berlin



\### Smart Parking Discovery \& Sharing Platform



ParkShare Berlin is a web-based smart parking platform designed to make finding and sharing parking spaces easier in Berlin, Germany.



The project combines parking discovery, location-based services, user authentication and parking booking functionality into one platform. It aims to connect parking space owners with drivers looking for convenient parking options.



\---



\## 🚀 Features



\### 📍 Parking Discovery

\- Interactive map-based parking discovery.

\- OpenStreetMap integration for geographical visualization.

\- Location-based parking discovery using browser geolocation.

\- Parking data import functionality using OpenStreetMap data.



\### 👤 User Authentication

\- User registration and login.

\- Separate owner and renter roles.

\- Password hashing for account security.

\- Token-based authentication.

\- Persistent authentication state in the frontend.



\### 🚗 Parking Management \& Bookings

\- Parking space management for owners.

\- Booking requests from renters.

\- Vehicle registration details during booking.

\- Booking time and availability management.

\- Owners can accept or reject booking requests.

\- Booking conflict and overlapping-time checks.

\- Dedicated booking management for users.



\### 🗺️ Location \& Mapping

\- OpenStreetMap-based geographical data.

\- Interactive map interface.

\- Location-aware parking discovery.



\---



\## 🛠️ Technology Stack



| Technology | Purpose |

|---|---|

| Python | Backend development |

| Flask | REST API and application backend |

| SQLite | Local database storage |

| HTML | Frontend structure |

| CSS | Frontend styling |

| JavaScript | Frontend functionality |

| Leaflet | Interactive maps |

| OpenStreetMap | Mapping and geographical data |

| Flask-CORS | Cross-origin communication |

| Requests | External API requests |



\---



\## 🏗️ Project Structure



```text

ParkShare-Berlin/

│

├── app.py

├── parkshare\_app\_auth\_bookings.py

├── import\_berlin\_parking.py

├── parkshare\_berlin\_auth\_booking\_frontend.html

├── requirements.txt

├── .gitignore

│

└── README.md

```



\*\*Main components:\*\*



\- `app.py` – Main Flask application.

\- `parkshare\_app\_auth\_bookings.py` – Authentication and booking functionality.

\- `import\_berlin\_parking.py` – Parking data import functionality.

\- `parkshare\_berlin\_auth\_booking\_frontend.html` – Web frontend and user interface.



\---



\## ⚙️ Installation \& Setup



\### 1. Clone the repository



```bash

git clone https://github.com/ayushbhardwaj-prog/ParkShare-Berlin.git

```



\### 2. Navigate into the project



```bash

cd ParkShare-Berlin

```



\### 3. Create a virtual environment



```bash

python -m venv venv

```



Activate it on Windows:



```powershell

.\\venv\\Scripts\\Activate

```



\### 4. Install dependencies



```bash

pip install -r requirements.txt

```



\### 5. Start the Flask application



```bash

python app.py

```



\### 6. Open the frontend



Open `parkshare\_berlin\_auth\_booking\_frontend.html` using Visual Studio Code Live Server.



\---



\## 🗄️ Database



ParkShare uses SQLite for local data persistence.



The database is generated and populated locally rather than included in the public GitHub repository.



The project includes a separate parking data import script for working with Berlin parking data.



\---



\## 🔮 Future Improvements



\- Real-time parking availability updates.

\- Integration of live parking occupancy information.

\- Payment gateway integration.

\- Improved parking search and filtering.

\- Distance-based parking recommendations.

\- Cloud deployment and scalable backend infrastructure.

\- Automated booking notifications.

\- Improved owner and renter dashboards.



\---



\## 🎯 Project Objective



The objective of ParkShare Berlin is to explore how location-based technologies and web application development can help address everyday urban parking challenges.



The project demonstrates practical implementation of backend development, database management, authentication, API integration, geographical data and interactive frontend development.



\---



\## 👨‍💻 Developer



\*\*Ayush Bhardwaj\*\*



Computer Science Student | Software Development



GitHub: https://github.com/ayushbhardwaj-prog



\---



\*ParkShare Berlin is an academic software development project and prototype. Parking information and availability should not be considered guaranteed real-time data.\*

