1. Install Dependencies

Open your terminal and run:

sudo apt update
sudo apt install python3 python3-pip git -y

2. Clone the Honeypot Repository
git clone https://github.com/Al1ex/MysqlHoneypot
cd MysqlHoneypot

3. Install Python Requirements
pip3 install -r requirements.txt


Most honeypots use Twisted or asyncio, so installation may take a moment.

4. Configure the Honeypot

Inside the project folder, look for:

config.json


Edit it:

nano config.json


You can set:

Port → (default MySQL port = 3306)

Log file path

Fake MySQL banner version

Response delays (to appear realistic)

Example minimal config:

{
  "port": 3306,
  "logfile": "honeypot.log",
  "fake_version": "5.7.29"
}


Save with CTRL + O, exit with CTRL + X.

5. Run the Honeypot
sudo python3 mysqlhoneypot.py


If the file name is different, use:

ls


to check the correct name.

6. Verify Honeypot is Running

Run:

sudo netstat -tulnp | grep 3306


You should see Python listening on 3306 instead of real MySQL.

7. Test It Using a SQL Client

From another machine or same machine:

mysql -h 127.0.0.1 -u root -p


It should pretend to be MySQL but log all attempts.

8. View Logs
cat honeypot.log


You’ll see attacker IPs, commands, brute-force attempts, login trials, etc.
