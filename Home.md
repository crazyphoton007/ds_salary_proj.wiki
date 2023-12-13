ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ ps aux | grep flask
ubuntu       489  0.0  0.0  13588  1572 pts/0    S+   05:54   0:00 grep --color=auto flask
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ sudo kill -9 489
kill: (489): No such process
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ /opt/conda/bin/python /mnt/app.py
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: on
Traceback (most recent call last):
  File "/mnt/app.py", line 39, in <module>
    app.run(host='0.0.0.0', port=5000, debug=True)
  File "/opt/conda/lib/python3.8/site-packages/flask/app.py", line 944, in run
    run_simple(host, port, self, **options)
  File "/opt/conda/lib/python3.8/site-packages/werkzeug/serving.py", line 1030, in run_simple
    s.bind(server_address)
OSError: [Errno 98] Address already in use
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ ps aux | grep flask
ubuntu       495  0.0  0.0  13588  1624 pts/0    S+   05:54   0:00 grep --color=auto flask
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ sudo kill -9 13588
kill: (13588): No such process
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ sudo kill -9 1624
kill: (1624): No such process
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ pggrep -f flask
bash: pggrep: command not found
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ pgrep -f flask
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ /opt/conda/bin/python /mnt/app.py
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: on
Traceback (most recent call last):
  File "/mnt/app.py", line 39, in <module>
    app.run(host='0.0.0.0', port=5000, debug=True)
  File "/opt/conda/lib/python3.8/site-packages/flask/app.py", line 944, in run
    run_simple(host, port, self, **options)
  File "/opt/conda/lib/python3.8/site-packages/werkzeug/serving.py", line 1030, in run_simple
    s.bind(server_address)
OSError: [Errno 98] Address already in use
ubuntu@run-657943f73c982929c7d0e0df-rc2l8:/mnt$ 