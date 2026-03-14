<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Axcess Consultancy Services</title>
    <style>
        /* General Styles */
        body { margin: 0; font-family: sans-serif; background-color: #f4f4f4; }
        .container { width: 90%; margin: auto; }

        /* Navigation Bar */
        header { background: #fff; padding: 15px 0; border-bottom: 1px solid #ddd; }
        nav { display: flex; justify-content: space-between; align-items: center; }
        .logo { font-weight: bold; font-size: 24px; color: #333; }
        .nav-links { list-style: none; display: flex; margin: 0; padding: 0; }
        .nav-links li { margin-left: 20px; font-size: 14px; text-transform: uppercase; }
        .nav-links a { text-decoration: none; color: #555; font-weight: bold; }

        /* Hero Section (Four Columns) */
        .hero { 
            display: flex; 
            color: white; 
            text-align: center;
            padding: 50px 0;
            background: linear-gradient(to right, #d4145a, #fbb03b, #8cc63f, #93278f);
        }
        .service-column { flex: 1; padding: 20px; }
        .service-column h2 { font-size: 20px; margin-bottom: 10px; }
        .service-column p { font-size: 14px; line-height: 1.6; }

        /* Statistics Section */
        .stats-container { display: flex; justify-content: space-around; padding: 40px 0; background: #fff; }
        .stat-box { text-align: center; }
        .stat-number { display: block; font-size: 32px; font-weight: bold; color: #333; }
        .stat-label { font-size: 12px; color: #777; text-transform: uppercase; }

        /* Buttons */
        .btn-work {
            background: #006400;
            color: white;
            padding: 10px 20px;
            border-radius: 25px;
            display: inline-block;
            margin: 20px 0;
            text-decoration: none;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <header>
        <nav class="container">
            <div class="logo">axcess <span style="color: #666; font-weight: normal;">CONSULTANCY SERVICES</span></div>
            <ul class="nav-links">
                <li><a href="#">Job Search</a></li>
                <li><a href="#">Home</a></li>
                <li><a href="#">Employers</a></li>
                <li><a href="#">Overseas</a></li>
                <li><a href="#">Contact Us</a></li>
            </ul>
        </nav>
    </header>

    <section class="hero">
        <div class="service-column">
            <h2>START YOUR OWN RECRUITMENT BUSINESS</h2>
            <p>*Zero Investment *24x7 Support</p>
        </div>
        <div class="service-column">
            <h2>STAFF SEARCH EMPLOYER CORNER</h2>
            <p>* Recruitment * Training * Payroll</p>
        </div>
        <div class="service-column">
            <h2>JOB SEARCH CANDIDATES CORNER</h2>
            <p>100% Job Guarantee | Free Services</p>
        </div>
        <div class="service-column">
            <h2>SUBMIT YOUR CV</h2>
            <p>Increases your chance 200X to get a job.</p>
        </div>
    </section>

    <div style="text-align: center;">
        <a href="#" class="btn-work">Find work today</a>
    </div>

    <section class="stats-container container">
        <div class="stat-box">
            <span class="stat-number">1,700</span>
            <span class="stat-label">Partners</span>
        </div>
        <div class="stat-box">
            <span class="stat-number">680</span>
            <span class="stat-label">Employers</span>
        </div>
        <div class="stat-box">
            <span class="stat-number">40,000+</span>
            <span class="stat-label">Live Jobs</span>
        </div>
        <div class="stat-box">
            <span class="stat-number">7,000,547</span>
            <span class="stat-label">Job Seekers</span>
        </div>
    </section>

</body>
</html>
