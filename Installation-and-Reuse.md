Homeplate is a web-based application that provides database and scheduling support
for a food distribution organization in South Carolina.

Installation: Homeplate runs on an Apache/MySQL/PHP server.  To install it, 

1. Download [Homeplate Demo](https://drive.google.com/drive/folders/1vSxTFmEhE2hsRFj8_IkwwXr_dzai7RHl?usp=sharing), which has 2 files: sh-homeplate.zip and homeplatedemodb.sql.
1. create a MySQL database "homeplatedemodb" on your server's localhost with user = "homeplatedb" and password = "foodyWr1"
1. Import the file "homeplatedemodb.sql" from your downloaded Demo Version into the 
database homeplatedemodb.
1. Uncompress the file "sh-homeplate.zip" into the root directory of your server's localhost.
1. Set your browser to the file sh-homeplate/index.php in the root directory.  You should see the Homeplate
login screen.  
1. Login with username = Bluffton and password = Truck to get driver access to Homeplate.  As a driver, you can record the weights food items picked up and dropped off at several locations.  For full administrative access to all routes and historical data, login with username = Admin1234567890 (same password).

Credits: Homeplate was developed in 2012 by Hartley Brody, Richardo Hopkins, 
Nicholas Wetzel, and Allen Tucker.  Since then, it has been significantly upgraded 
and the current version is hosted by CourseVector.

License: GNU General Public License v3.0 (https://www.gnu.org/licenses/gpl.txt)

For more details on using Homeplate as a project in a CO-FOSS course, see our textbook
(https://npfi.org/teaching-resources/).

For other questions, please contact [Allen Tucker](mailto:allen@npfi.org).
