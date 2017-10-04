<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
<head>
	<title>Mattis Birkhahn</title>
	<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
	<meta name="description" content="" />
	<meta name="keywords" content="" />
	<meta name="robots" content="index,follow" />
	<link rel="stylesheet" type="text/css" href="styles.css" />
	<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css"/>
</head>
<body>
<header class="container">
    <div class="row">
      <a class="btn main" href="Titlepage.html"><h1 class="col-sm-8">Mattis</h1></a>
      <nav class="col-sm-8 text-right">
        <p><a class="btn btn-primary" href="Blog.html">Blog</a></p>
        <p><a class="btn btn-primary" href="Contact.html">Contact</a></p>
		<p><a class="btn btn-primary" href="Login.html">Log In</a></p>
		<p><a class="btn btn-primary" href="Pictures.html">Pictures</a></p>
      </nav>
    </div>
  </header>
  <section class="jumbotron">
    <div class="container">
      <div class="row text-center">
        <h2>Omw 2 Belfast</h2>
        <h3>Let's experience Erasmus</h3>
        <a class="btn btn-primary" href="Blog.html">See it</a>
      </div>
    </div>
  </section>
  <section class="container">
    <div class="row">
      <div class="col-sm-6">
        <p><a class="btn btn-primary" href="#">About myself</a></p>
        <a><img src="myself.png"></a>
      </div>
      <div class="col-sm-6">
        <p><a class="btn btn-primary" href="#">My life as a student</a></p>
        <img src="student.png">
      </div>
      <div class="row text-center">
    </div>
  </section>
  <footer class="container">
    <div class="row">
      <p class="col-sm-4">&copy; Mattis</p>
      <ul class="col-sm-8">
        <li class="col-sm-1">
          <img src="https://s3.amazonaws.com/codecademy-content/projects/make-a-website/lesson-4/twitter.svg">
        </li>
        <li class="col-sm-1">
          <img src="https://s3.amazonaws.com/codecademy-content/projects/make-a-website/lesson-4/facebook.svg">
        </li>
        <li class="col-sm-1">
          <img src="https://s3.amazonaws.com/codecademy-content/projects/make-a-website/lesson-4/instagram.svg">
        </li>
        <li class="col-sm-1">
          <img src="https://s3.amazonaws.com/codecademy-content/projects/make-a-website/lesson-4/medium.svg">
        </li>
      </ul>
    </div>
  </footer>
</body>
<style>
body {
  font-family: 'Roboto', sans-serif;
  font-weight: 300;
}

header {
  padding: 20px 0;
}

header .row,
footer .row {
  display: flex;
  align-items: center;
}

header h1 {
  font-weight: 700;
  margin: 0;
}

header nav {
  display: flex;
  justify-content: flex-end;
}

header p {
  padding: 0 20px;
  margin: 0;
}

.jumbotron {
  display: flex;
  align-items: center;
  background-image: url('https://image.jimcdn.com/app/cms/image/transf/dimension=420x1024:format=png/path/s116129fa441ca355/image/i75fee21d6a45f3c1/version/1501004457/image.png');
  background-size: cover;
  color: #ffffff;
  height: 1000px;
  text-shadow: 0.25px 0.25px 0.25px #000000;
}

.jumbotron h2 {
  font-size: 60px;
  font-weight: 700;
  margin: 0;
  color: #fff;
}

.jumbotron h3 {
  margin: 0 0 20px;
  color: #fff;
}

section .row img {
  margin: 0 0 30px;
  width: 100%;
}

.col-md-6 {
  margin: 0 0 30px;
}

.btn.main{
  border-radius: 4px;
  border: 2px;
  color: black;
  text-shadow: none;
  background-color: #ffffff;
}
.btn.main:hover {
  color: #ffffff;
  background-color: black;
}

.btn.btn-primary {
  border-radius: 2px;
  border: 0px;
  color: chocolate;
  text-shadow: none;
  background-color: #ffffff;
}

.btn.btn-primary:hover {
  color: #ffffff;
  background-color: chocolate;
}

.btn-secondary {
  background-color: #E8DFE0;
  color: #ffffff;
  margin: 0 0 30px;
}

footer {
  font-size: 12px;
  padding: 20px 0;
}

footer .col-sm-8 {
  display: flex;
  justify-content: flex-end;
}

footer ul {
  list-style: none;
}

footer li img {
  width: 32px;
  height: 32px;
}
</style>
</html>