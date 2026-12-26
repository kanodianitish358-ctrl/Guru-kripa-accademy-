# Guru-kripa-accademy-
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #f4f7fb;
  color: #222;
  line-height: 1.6;
}

header {
  background: #123b70;
  color: white;
  padding: 18px 5%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

.logo {
  font-size: 22px;
  font-weight: bold;
}

nav {
  display: flex;
  gap: 18px;
}

nav a {
  color: white;
  text-decoration: none;
}

nav a:hover {
  color: #ffd166;
}

.menu-btn {
  display: none;
  background: transparent;
  border: none;
  color: white;
  font-size: 25px;
}

.hero {
  background: linear-gradient(120deg, #123b70, #2477b8);
  color: white;
  text-align: center;
  padding: 100px 20px;
}

.hero h1 {
  font-size: 38px;
  margin-bottom: 15px;
}

.hero p {
  font-size: 20px;
  margin-bottom: 25px;
}

.btn {
  display: inline-block;
  background: #ffbd35;
  color: #172b4d;
  padding: 12px 22px;
  border: none;
  border-radius: 6px;
  text-decoration: none;
  cursor: pointer;
  font-weight: bold;
}

section {
  padding: 55px 8%;
  text-align: center;
}

section h2 {
  color: #123b70;
  margin-bottom: 25px;
  font-size: 28px;
}

.class-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
  gap: 15px;
}

.class-card, .panel {
  background: white;
  padding: 25px;
  border-radius: 10px;
  box-shadow: 0 3px 12px #00000012;
}

.class-card {
  color: #123b70;
  font-weight: bold;
}

.panel {
  max-width: 600px;
  margin: auto;
}

.panel h3 {
  margin-bottom: 10px;
}

form {
  max-width: 450px;
  margin: auto;
  display: grid;
  gap: 14px;
}

input, select {
  width: 100%;
  padding: 13px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 16px;
}

.note {
  font-size: 13px;
  margin-top: 12px;
  color: #666;
}

footer {
  background: #123b70;
  color: white;
  text-align: center;
  padding: 20px;
}

@media (max-width: 700px) {
  .menu-btn {
    display: block;
  }

  nav {
    display: none;
    flex-direction: column;
    width: 100%;
    padding-top: 15px;
  }

  nav.show {
    display: flex;
  }

  .hero h1 {
    font-size: 28px;
  }
}
