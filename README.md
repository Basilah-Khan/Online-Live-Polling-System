# 🗳️ Online Live Polling System

## ✨ Key Features

- **🚀 Real-time Interaction:** Experience live updates as votes are cast.
- **📊 Dynamic Analytics:** Visual representation of poll results in real-time.
- **📱 Responsive Design:** Fully optimized for mobile, tablet, and desktop viewing.
- **🔒 Secure Voting:** Robust mechanisms to ensure integrity and prevent duplicate voting.
- **🛠 Easy Management:** Intuitive dashboard for creating and managing polls.

---

## 🚀 Getting Started

Follow these steps to get your local development environment up and running.

### Prerequisites

- PHP >= 8.2
- Composer
- Node.js & NPM
- Database (MySQL, PostgreSQL, or SQLite)

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Basilah-Khan/Online-Live-Polling-System.git
   cd Online-Live-Polling-System
   ```

2. **Install Dependencies:**
   ```bash
   composer install
   npm install
   ```

3. **Environment Configuration:**
   Copy the example environment file and configure your database settings.
   ```bash
   cp .env.example .env
   ```

4. **Generate Application Key:**
   ```bash
   php artisan key:generate
   ```

5. **Run Migrations:**
   ```bash
   php artisan migrate
   ```

6. **Start the Development Server:**
   Run the following command to start the Laravel server:
   ```bash
   php artisan serve
   ```
---

## 📖 Usage

- Visit `http://localhost:8000` to access the application.
- Create your first poll via the dashboard.
- Share the link and watch the results roll in live!
