<?php
include("./Config/Config.php");

if ($_SERVER["REQUEST_METHOD"] == "POST") {
  $name     = $_POST['name'];
  $gender   = $_POST['gender'];
  $email    = $_POST['email'];
  $phone    = $_POST['phoneno'];
  $age      = $_POST['Age'];
  $password = password_hash($_POST['password'], PASSWORD_DEFAULT); // Secure hashing

  $image_name = basename($_FILES["image"]["name"]);
  $target_dir = "uploads/";
  $target_file = $target_dir . $image_name;

  if (move_uploaded_file($_FILES['image']['tmp_name'], $target_file)) {
    $stmt = $conn->prepare("INSERT INTO registerpage (Name, Gender, Email, PhoneNo, Age, Password, Image) VALUES (?, ?, ?, ?, ?, ?, ?)");
    $stmt->bind_param("ssssiss", $name, $gender, $email, $phone, $age, $password, $image_name);

    if ($stmt->execute()) {
      header("Location: RegisterPage2.php");
      exit();
    } else {
      echo "Error inserting data: " . $stmt->error;
    }

    $stmt->close();
  } else {
    echo "Error uploading file.";
  }

  $conn->close();
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Register | BinDahej Shaadi</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet" />
  <link rel="stylesheet" href="./css/registerpage.css" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600&family=Great+Vibes&display=swap" rel="stylesheet">
</head>
<body>

   <header>
    <div class="container">
      <div class="logo">BinDahej Shaadi</div>
      <nav>
        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#">Matches</a></li>
          <li><a href="#">Premium</a></li>
          <li><a href="#">Success Stories</a></li>
        </ul>
      </nav>
      <div class="auth">
        <a href="register.php" class="btn">Register</a>
        <a href="login.php" class="btn btn-outline">Login</a>
      </div>
    </div>
  </header>

  <div class="container register-container">
    <h2 class="text-center mb-4">Create Your Profile</h2>
    <form method="POST" enctype="multipart/form-data">
      <div class="row mb-3">
        <div class="col-sm-12 col-md-6">
          <label for="fullName" class="form-label">Full Name</label>
          <input type="text" class="form-control" id="fullName" name="name" placeholder="Enter your full name" required>
        </div>
        <div class="col-sm-12 col-md-6">
          <label for="gender" class="form-label">Gender</label>
          <select name="gender" class="form-select" id="gender" required>
            <option value="">--Select--</option>
            <option value="male">Male</option>
            <option value="female">Female</option>
          </select>
        </div>
      </div>

      <div class="row mb-3">
        <div class="col-sm-12 col-md-6">
          <label for="email" class="form-label">Email Address</label>
          <input type="email" name="email" class="form-control" id="email" placeholder="Enter your email" required>
        </div>
        <div class="col-sm-12 col-md-6">
          <label for="phone" class="form-label">Phone Number</label>
          <input type="tel" name="phoneno" class="form-control" id="phone" placeholder="Enter your phone number" required>
        </div>
      </div>

      <div class="row mb-3">
        <div class="col-sm-12 col-md-6">
          <label for="" class="form-label">Age</label>
          <input type="number" name="Age" class="form-control" id="dob" required>
        </div>
        <div class="col-sm-12 col-md-6">
          <label for="password" class="form-label">Create Password</label>
          <input type="password" name="password" class="form-control" id="password" placeholder="Create a password" required>
        </div>
      </div>
        
    

      <div class="image-inputs">
        <label>Upload Your Favourite Image</label>
        <input type="file" name="image" accept="image/*" />
        </div>

      <div class="text-center">
        <input type="submit" value="Next" class="btn btn-register btn-primary">
      </div>
    </form>
  </div>
  <footer>
    <div class="container footer-grid">
      <div class="footer-logo">
        <h3>BinDahej Shaadi</h3>
        <p>India’s trusted dowry-free matrimonial platform</p>
      </div>
      <div class="footer-links">
        <h4>Pages</h4>
        <ul>
          <li><a href="#">Home</a></li>
          <li><a href="#">Browse Matches</a></li>
          <li><a href="#">Premium Plans</a></li>
          <li><a href="#">Success Stories</a></li>
          <li><a href="#">Login</a></li>          
          <li><a href="#">Register</a></li>
        </ul>
      </div>
      <div class="footer-support">
        <h4>Support</h4>
        <ul>
          <li><a href="#">Help Center</a></li>
          <li><a href="#">Privacy Policy</a></li>
          <li><a href="#">Terms of Service</a></li>
          <li><a href="#">Contact Us</a></li>
        </ul>
      </div>
      <div class="footer-social">
        <h4>Connect</h4>
        <p>Email: support@bindahejshaadi.com</p>
        <p>Phone: +91-9876543210</p>
        <div class="social-icons">
          <a href="#">Facebook</a> | <a href="#">Instagram</a> | <a href="#">YouTube</a>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <p>&copy; 2025 BinDahej Shaadi. All Rights Reserved.</p>
    </div>
  </footer>

</body>
</html>
