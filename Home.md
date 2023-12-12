ubuntu@run-6578bf6fdea1172dfb55e026-4wdrk:/mnt$ kill -9 5000
bash: kill: (5000) - No such process
ubuntu@run-6578bf6fdea1172dfb55e026-4wdrk:/mnt$ /opt/conda/bin/python /mnt/app.py
 * Serving Flask app 'app'
 * Debug mode: on
Address already in use
Port 5000 is in use by another program. Either identify and stop that program, or start the server with a different port.
ubuntu@run-6578bf6fdea1172dfb55e026-4wdrk:/mnt$ lsof -i :5000
bash: lsof: command not found
ubuntu@run-6578bf6fdea1172dfb55e026-4wdrk:/mnt$ 