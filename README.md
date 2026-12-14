# Malaz_-business--manager
عباره عن موقع لي شركه مبيعات مخزون وديون 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Malaz Digital Studio | نظام إدارة الأعمال</title>

<style>
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: Tahoma, Arial, sans-serif;
}

body {
    background: #f4f1f8;
    color: #292238;
}

header {
    background: linear-gradient(135deg, #241332, #68418a);
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    font-size: 27px;
    margin-bottom: 10px;
}

header p {
    color: #e7d8f5;
}

.container {
    width: 95%;
    max-width: 1200px;
    margin: 25px auto;
}

.profile {
    background: white;
    padding: 20px;
    border-radius: 15px;
    display: flex;
    align-items: center;
    gap: 20px;
    margin-bottom: 25px;
    box-shadow: 0 3px 12px #ddd;
}

.profile img {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
}

.profile h2 {
    color: #68418a;
    margin-bottom: 8px;
}

.dashboard {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(180px,1fr));
    gap: 15px;
    margin-bottom: 25px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 14px;
    box-shadow: 0 3px 10px #ddd;
    text-align: center;
}

.card h3 {
    color: #68418a;
    font-size: 15px;
    margin-bottom: 12px;
}

.card p {
    font-size: 23px;
    font-weight: bold;
}

nav {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 20px;
}

button {
    border: none;
    padding: 12px 18px;
    border-radius: 8px;
    background: #68418a;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #43245d;
}

.section {
    background: white;
    padding: 20px;
    border-radius: 15px;
    margin-bottom: 20px;
    box-shadow: 0 3px 10px #ddd;
}

.section h2 {
    color: #68418a;
    margin-bottom: 18px;
}

input, select, textarea {
    width: 100%;
    padding: 12px;
    margin: 7px 0;
    border: 1px solid #ddd;
    border-radius: 8px;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 15px;
}

th, td {
    border: 1px solid #eee;
    padding: 12px;
    text-align: center;
}

th {
    background: #68418a;
    color: white;
}

.hidden {
    display: none;
}

footer {
    text-align: center;
    background: #241332;
    color: white;
    padding: 20px;
    margin-top: 30px;
}

@media(max-width:600px) {
    .profile {
        flex-direction: column;
        text-align: center;
    }

    table {
        font-size: 12px;
    }
}
</style>
</head>

<body>

<header>
    <h1>Malaz Business Manager</h1>
    <p>نظام ذكي لإدارة المحلات والشركات والمشروعات</p>
</header>

<div class="container">

    <div class="profile">
        <img src="profile.jpg" alt="Malaz">
        <div>
            <h2>Malaz Sulieman Hassan</h2>
            <p>Computer Science Student | Web Developer</p>
           
