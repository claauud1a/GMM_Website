
# Graduate Student Maker's Market

University of Arkansas | Capstone Project | 2023

## About

The Graduate Student Maker's Market is an online marketplace 
designed to help student artists and entrepreneurs showcase 
their products and grow their businesses.

Our team improved the existing platform by creating a more 
interactive shopping experience. Customers can explore a 
virtual art gallery, view products in 3D, and use their phone 
camera to visualize artwork in their own space before making 
a purchase.

## Project Showcase

- [Watch Project Demonstration](https://drive.google.com/file/d/1WguCF_Atw77Qc3seRSFh0ANlod01__V3/view?usp=drive_link)
- [View Final PowerPoint Presentation]([https://docs.google.com/presentation/d/17NV8VgRqLYQZ_kSwedc2vT4VjPU6h7lo/edit?usp=drive_link&ouid=103609973196267274413&rtpof=true&sd=true](https://drive.google.com/file/d/1h9nMEnfGRy10pNHGl3pCZLiIsPRU1YHn/view?usp=drive_link))

## Key Features

- Interactive virtual marketplace
- Augmented reality (AR) product visualization
- 3D product displays
- Community event calendar
- Improved website design and accessibility
- Direct links to individual sellers' websites

## My Contributions

- Developed additional community engagement features.
- Assisted with front-end development and website design.
- Managed 2D and 3D digital assets.
- Worked on website networking and server configuration.
- Implemented navigation between the storefront and application.
- Collaborated with project sponsors to address business needs.

## Technologies Used

- JavaScript
- HTML & CSS
- Node.js
- Express.js
- MySQL
- Unity
- WebGL & WebXR
- Three.js
- FrameVR
- Polycam
- FullCalendar

## Project Team

- Claudia Mercado
- Eric Lee
- Kyle Powell
- Elizabeth Schmidt

# Notes
This repository is using a dummy .env file for security reasons. Please get the missing file from the sponsors of this project. You will also need to update your repository GitHub secrets to include your server's hostname, RSA key, etc. if you would like automated deployments to work. For more information about how deployments work, please read: https://docs.github.com/en/actions/deployment/about-deployments/deploying-with-github-actions

# Setting Up MySQL Database
There is no cloud based server or database currently running but the following outlines how to set up a basic database for testing purposes.

1.) Download installer from https://dev.mysql.com/downloads/installer/
2.) Run installer and select either the full setup type or a custom setup with the mysql server and mysql workbench
3.) Config Type: Development -> Next -> Next -> Set Personal Root Password -> Add User (DB Admin) (Fill with env file info or set new and create new env)(localhost recommended when server is for local use)(do not use same password as root password) -> OK -> Next -> Next -> Next -> Execute -> Finish
4.) Open MySQL Workbench -> click local instance -> open sql script (makermarket.sql) -> lightning bolt to execute

# Running Website w/ Node.js
In terminal from folder /GMM_website run:
1.) npm install dotenv (once to install dependancy)
2.) node main.js (to run website)
3.) http://localhost:3001/ (in browser to view website)
