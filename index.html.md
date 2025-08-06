/* General Reset */
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f5f7fa;
  color: #333;
}

/* Header */
header {
  background: #004080;
  color: white;
  padding: 15px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header .logo {
  font-size: 20px;
  font-weight: bold;
}

header nav a {
  color: white;
  margin: 0 10px;
  text-decoration: none;
}

header nav a:hover,
header nav a.active {
  text-decoration: underline;
}

/* Hero Section */
.hero {
  text-align: center;
  padding: 80px 20px;
  background: linear-gradient(135deg, #004080, #0073e6);
  color: white;
}

.hero h1 {
  font-size: 36px;
}

.hero span {
  color: #ffd700;
}

.hero p {
  font-size: 18px;
  margin: 10px 0 20px;
}

.btn {
  background: #ffd700;
  color: #004080;
  padding: 12px 25px;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
}

.btn:hover {
  background: #ffcc00;
}

/* Features Section */
.features {
  max-width: 1000px;
  margin: 40px auto;
  text-align: center;
  padding: 20px;
}

.features h2 {
  margin-bottom: 30px;
  color: #004080;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 0 5px rgba(0,0,0,0.1);
}

.card h3 {
  margin-top: 0;
}

/* Footer */
footer {
  background: #004080;
  color: white;
  text-align: center;
  padding: 15px;
  margin-top: 30px;
}