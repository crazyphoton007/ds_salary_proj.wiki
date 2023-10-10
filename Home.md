<html>
<body>
<!--StartFragment-->

Oct 09 2023 21:01:12 -0500 | Validating registry credentials |   |   |  
-- | -- | -- | -- | --
Oct 09 2023 21:01:13 -0500 | Leasing buildkit worker |   |   |  
Oct 09 2023 21:01:57 -0500 | Confirming buildkitd connectivity |   |   |  
Oct 09 2023 21:01:57 -0500 | Buildkitd connectivity established |   |   |  
Oct 09 2023 21:01:57 -0500 | Fetching remote context |   |   |  
Oct 09 2023 21:01:57 -0500 | #1 [internal] load .dockerignore |   |   |  
Oct 09 2023 21:01:57 -0500 | #1 transferring context: 2B done |   |   |  
Oct 09 2023 21:01:57 -0500 | #1 DONE 0.0s |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #2 [internal] load build definition from Dockerfile |   |   |  
Oct 09 2023 21:01:57 -0500 | #2 transferring dockerfile: 1.59kB done |   |   |  
Oct 09 2023 21:01:57 -0500 | #2 DONE 0.0s |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #3 [internal] load metadata for 100.97.188.95:5000/dominodatalab/environment:6409e0590eb80218c144663f-3 |   |   |  
Oct 09 2023 21:01:57 -0500 | #3 DONE 0.5s |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #4 [ 1/17] FROM 100.97.188.95:5000/dominodatalab/environment:6409e0590eb80218c144663f-3@sha256:1489eaf34f5c61b9b2ad34746b06e8fb00976e7d38dac0f34b4a47b0d0249b60 |   |   |  
Oct 09 2023 21:01:57 -0500 | #4 resolve 100.97.188.95:5000/dominodatalab/environment:6409e0590eb80218c144663f-3@sha256:1489eaf34f5c61b9b2ad34746b06e8fb00976e7d38dac0f34b4a47b0d0249b60 0.0s done |   |   |  
Oct 09 2023 21:01:57 -0500 | #4 DONE 0.0s |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #5 [internal] load build context |   |   |  
Oct 09 2023 21:01:57 -0500 | #5 transferring context: 201B 0.0s done |   |   |  
Oct 09 2023 21:01:57 -0500 | #5 DONE 0.0s |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #6 [ 2/17] RUN echo "ubuntu    ALL=NOPASSWD: ALL" >> /etc/sudoers |   |   |  
Oct 09 2023 21:01:57 -0500 | #6 CACHED |   |   |  
Oct 09 2023 21:01:57 -0500 |   |   |   |  
Oct 09 2023 21:01:57 -0500 | #7 [ 3/17] RUN sudo apt-get update &&     sudo apt-get install -y build-essential cmake |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.055 Get:1 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.066 Get:2 https://cloud.r-project.org/bin/linux/ubuntu focal-cran40/ InRelease [3,622 B] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.075 Get:3 https://dl.yarnpkg.com/debian stable InRelease [17.1 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.111 Get:4 https://deb.nodesource.com/node_18.x focal InRelease [4,583 B] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.167 Hit:5 http://archive.ubuntu.com/ubuntu focal InRelease |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.173 Hit:6 http://ppa.launchpad.net/cran/libgit2/ubuntu focal InRelease |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.207 Get:7 http://apt.postgresql.org/pub/repos/apt focal-pgdg InRelease [123 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.219 Get:8 https://cloud.r-project.org/bin/linux/ubuntu focal-cran40/ Packages [88.0 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.240 Get:9 http://archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.273 Err:3 https://dl.yarnpkg.com/debian stable InRelease |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.273   The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx> |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.324 Get:11 http://ppa.launchpad.net/deadsnakes/ppa/ubuntu focal InRelease [18.1 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.377 Get:12 http://security.ubuntu.com/ubuntu focal-security/main amd64 Packages [3,109 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.428 Get:13 https://deb.nodesource.com/node_18.x focal/main amd64 Packages [776 B] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.461 Get:14 http://security.ubuntu.com/ubuntu focal-security/multiverse amd64 Packages [29.3 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.461 Get:15 http://security.ubuntu.com/ubuntu focal-security/universe amd64 Packages [1,117 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.467 Get:16 http://security.ubuntu.com/ubuntu focal-security/restricted amd64 Packages [2,896 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.545 Get:17 http://archive.ubuntu.com/ubuntu focal-backports InRelease [108 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.628 Get:10 https://packagecloud.io/github/git-lfs/ubuntu focal InRelease [25.7 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.828 Get:18 http://ppa.launchpad.net/deadsnakes/ppa/ubuntu focal/main amd64 Packages [29.5 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:01:59 -0500 | #7 1.845 Get:19 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages [3,597 kB] |   |   |  
Oct 09 2023 21:01:59 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 1.957 Get:20 http://apt.postgresql.org/pub/repos/apt focal-pgdg/main amd64 Packages [480 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.297 Get:22 http://archive.ubuntu.com/ubuntu focal-updates/universe amd64 Packages [1,421 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.320 Get:23 http://archive.ubuntu.com/ubuntu focal-updates/restricted amd64 Packages [3,046 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.471 Get:24 http://archive.ubuntu.com/ubuntu focal-updates/multiverse amd64 Packages [32.0 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.471 Get:25 http://archive.ubuntu.com/ubuntu focal-backports/universe amd64 Packages [28.6 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.471 Get:26 http://archive.ubuntu.com/ubuntu focal-backports/main amd64 Packages [55.2 kB] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.559 Get:21 https://packagecloud.io/github/git-lfs/ubuntu focal/main amd64 Packages [3,322 B] |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.811 Fetched 16.5 MB in 2s (9,519 kB/s) |   |   |  
Oct 09 2023 21:02:00 -0500 |   |   |   |  
Oct 09 2023 21:02:00 -0500 | #7 2.811 Reading package lists... |   |   |  
Oct 09 2023 21:02:01 -0500 |   |   |   |  
Oct 09 2023 21:02:01 -0500 |   |   |   |  
Oct 09 2023 21:02:02 -0500 | #7 4.017 W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: https://dl.yarnpkg.com/debian stable InRelease: The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx> |   |   |  
Oct 09 2023 21:02:02 -0500 |   |   |   |  
Oct 09 2023 21:02:02 -0500 | #7 4.017 W: Failed to fetch https://dl.yarnpkg.com/debian/dists/stable/InRelease  The following signatures were invalid: EXPKEYSIG 23E7166788B63E1E Yarn Packaging <yarn@dan.cx> |   |   |  
Oct 09 2023 21:02:02 -0500 |   |   |   |  
Oct 09 2023 21:02:02 -0500 | #7 4.017 W: Some index files failed to download. They have been ignored, or old ones used instead. |   |   |  
Oct 09 2023 21:02:02 -0500 |   |   |   |  
Oct 09 2023 21:02:02 -0500 | #7 4.093 Reading package lists... |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.207 Building dependency tree... |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.404 Reading state information... |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573 build-essential is already the newest version (12.8ubuntu1.1). |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573 The following packages were automatically installed and are no longer required: |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   gyp libc-ares2 libiodbc2 libjs-inherits libjs-is-typedarray libjs-psl |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   libjs-typedarray-to-buffer libuv1-dev node-abbrev node-ajv node-ansi |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-ansi-align node-ansi-regex node-ansi-styles node-ansistyles node-aproba |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-archy node-are-we-there-yet node-asap node-asn1 node-assert-plus |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-asynckit node-aws-sign2 node-aws4 node-balanced-match node-bcrypt-pbkdf |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-bl node-bluebird node-boxen node-brace-expansion node-builtin-modules |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-builtins node-cacache node-call-limit node-camelcase node-caseless |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-chalk node-chownr node-ci-info node-cli-boxes node-cliui node-clone |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-co node-color-convert node-color-name node-colors node-columnify |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-combined-stream node-concat-map node-concat-stream node-config-chain |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-configstore node-console-control-strings node-copy-concurrently |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-core-util-is node-cross-spawn node-crypto-random-string node-cyclist |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-dashdash node-debug node-decamelize node-decompress-response |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-deep-extend node-defaults node-define-properties node-delayed-stream |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-delegates node-detect-indent node-detect-newline node-dot-prop |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-duplexer3 node-duplexify node-ecc-jsbn node-editor node-encoding |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-end-of-stream node-err-code node-errno node-es6-promise |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-escape-string-regexp node-execa node-extend node-extsprintf |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-fast-deep-equal node-find-up node-flush-write-stream node-forever-agent |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-form-data node-from2 node-fs-vacuum node-fs-write-stream-atomic |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-fs.realpath node-function-bind node-gauge node-genfun |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.573   node-get-caller-file node-get-stream node-getpass node-glob node-got |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-graceful-fs node-har-schema node-har-validator node-has-flag |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-has-symbol-support-x node-has-to-string-tag-x node-has-unicode |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-hosted-git-info node-http-signature node-iconv-lite node-iferr |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-import-lazy node-imurmurhash node-inflight node-inherits node-ini |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-invert-kv node-ip node-ip-regex node-is-npm node-is-obj node-is-object |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-is-path-inside node-is-plain-obj node-is-retry-allowed node-is-stream |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-is-typedarray node-isarray node-isexe node-isstream node-isurl |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-jsbn node-json-parse-better-errors node-json-schema |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-json-schema-traverse node-json-stable-stringify |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-json-stringify-safe node-jsonify node-jsonparse node-jsonstream |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-jsprim node-latest-version node-lazy-property node-lcid node-libnpx |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-locate-path node-lockfile node-lodash node-lodash-packages |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-lowercase-keys node-lru-cache node-make-dir node-mem node-mime |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-mime-types node-mimic-fn node-mimic-response node-minimatch |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-minimist node-mississippi node-mkdirp node-move-concurrently node-ms |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-mute-stream node-nopt node-normalize-package-data node-npm-bundled |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-npm-package-arg node-npm-run-path node-npmlog node-number-is-nan |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-oauth-sign node-object-assign node-once node-opener node-os-locale |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-os-tmpdir node-osenv node-p-cancelable node-p-finally node-p-is-promise |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-p-limit node-p-locate node-p-timeout node-package-json |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-parallel-transform node-path-exists node-path-is-absolute |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-path-is-inside node-performance-now node-pify node-prepend-http |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-process-nextick-args node-promise-inflight node-promise-retry |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-promzard node-proto-list node-prr node-pseudomap node-psl node-pump |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-pumpify node-punycode node-qs node-qw node-rc node-read |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-read-package-json node-readable-stream node-registry-auth-token |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-registry-url node-request node-require-directory |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-require-main-filename node-resolve node-resolve-from node-retry |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-rimraf node-run-queue node-safe-buffer node-semver node-semver-diff |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-set-blocking node-sha node-shebang-command node-shebang-regex |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-signal-exit node-slash node-slide node-sorted-object node-spdx-correct |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-spdx-exceptions node-spdx-expression-parse node-spdx-license-ids |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-sshpk node-ssri node-stream-each node-stream-iterate node-stream-shift |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-strict-uri-encode node-string-decoder node-string-width node-strip-ansi |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-strip-eof node-strip-json-comments node-supports-color node-tar |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-term-size node-text-table node-through node-through2 node-timed-out |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-tough-cookie node-tunnel-agent node-tweetnacl node-typedarray |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-typedarray-to-buffer node-uid-number node-unique-filename |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-unique-string node-unpipe node-uri-js node-url-parse-lax |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-url-to-options node-util-deprecate node-uuid |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-validate-npm-package-license node-validate-npm-package-name node-verror |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-wcwidth.js node-which node-which-module node-wide-align |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-widest-line node-wrap-ansi node-wrappy node-write-file-atomic |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-xdg-basedir node-xtend node-y18n node-yallist node-yargs |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574   node-yargs-parser |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574 Use 'sudo apt autoremove' to remove them. |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.574 The following additional packages will be installed: |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.575   cmake-data libarchive13 libjsoncpp1 librhash0 |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.576 Suggested packages: |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.576   cmake-doc ninja-build lrzip |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.600 The following NEW packages will be installed: |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.601   cmake cmake-data libarchive13 libjsoncpp1 librhash0 |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.795 0 upgraded, 5 newly installed, 0 to remove and 260 not upgraded. |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.795 Need to get 5,797 kB of archives. |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.795 After this operation, 29.2 MB of additional disk space will be used. |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:03 -0500 | #7 5.795 Get:1 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 cmake-data all 3.16.3-1ubuntu1.20.04.1 [1,613 kB] |   |   |  
Oct 09 2023 21:02:03 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 5.909 Get:2 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 libarchive13 amd64 3.4.0-2ubuntu1.2 [327 kB] |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 5.909 Get:3 http://archive.ubuntu.com/ubuntu focal/main amd64 libjsoncpp1 amd64 1.7.4-3.1ubuntu2 [75.6 kB] |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 5.909 Get:4 http://archive.ubuntu.com/ubuntu focal/main amd64 librhash0 amd64 1.3.9-1 [113 kB] |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 5.910 Get:5 http://archive.ubuntu.com/ubuntu focal-updates/main amd64 cmake amd64 3.16.3-1ubuntu1.20.04.1 [3,668 kB] |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.390 debconf: unable to initialize frontend: Dialog |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.390 debconf: (Dialog frontend will not work on a dumb terminal, an emacs shell buffer, or without a controlling terminal.) |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.390 debconf: falling back to frontend: Readline |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.399 debconf: unable to initialize frontend: Readline |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.399 debconf: (This frontend requires a controlling tty.) |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.399 debconf: falling back to frontend: Teletype |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.403 dpkg-preconfigure: unable to re-open stdin: |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.469 Fetched 5,797 kB in 0s (16.3 MB/s) |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.557 Selecting previously unselected package cmake-data. |   |   |  
Oct 09 2023 21:02:04 -0500 |   |   |   |  
Oct 09 2023 21:02:04 -0500 | #7 6.557 (Reading database ...  (Reading database ... 5% (Reading database ... 10% (Reading database ... 15% (Reading database ... 20% (Reading database ... 25% (Reading database ... 30% (Reading database ... 35% (Reading database ... 40% |   |   |  
Oct 09 2023 21:02:04 -0500 | (Reading database ... 45% (Reading database ... 50% (Reading database ... 55% (Reading database ... 60% |   |   |  
Oct 09 2023 21:02:04 -0500 | (Reading database ... 65% (Reading database ... 70% |   |   |  
Oct 09 2023 21:02:04 -0500 | (Reading database ... 75% (Reading database ... 80% |   |   |  
Oct 09 2023 21:02:05 -0500 | (Reading database ... 85% (Reading database ... 90% |   |   |  
Oct 09 2023 21:02:05 -0500 | (Reading database ... 95% (Reading database ... 100% (Reading database ... 133343 files and directories currently installed.) |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.267 Preparing to unpack .../cmake-data_3.16.3-1ubuntu1.20.04.1_all.deb ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.276 Unpacking cmake-data (3.16.3-1ubuntu1.20.04.1) ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.668 Selecting previously unselected package libarchive13:amd64. |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.681 Preparing to unpack .../libarchive13_3.4.0-2ubuntu1.2_amd64.deb ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.703 Unpacking libarchive13:amd64 (3.4.0-2ubuntu1.2) ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.782 Selecting previously unselected package libjsoncpp1:amd64. |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.794 Preparing to unpack .../libjsoncpp1_1.7.4-3.1ubuntu2_amd64.deb ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.797 Unpacking libjsoncpp1:amd64 (1.7.4-3.1ubuntu2) ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.863 Selecting previously unselected package librhash0:amd64. |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.875 Preparing to unpack .../librhash0_1.3.9-1_amd64.deb ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.879 Unpacking librhash0:amd64 (1.3.9-1) ... |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:05 -0500 | #7 7.920 Selecting previously unselected package cmake. |   |   |  
Oct 09 2023 21:02:05 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 7.933 Preparing to unpack .../cmake_3.16.3-1ubuntu1.20.04.1_amd64.deb ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 7.936 Unpacking cmake (3.16.3-1ubuntu1.20.04.1) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.351 Setting up libarchive13:amd64 (3.4.0-2ubuntu1.2) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.362 Setting up librhash0:amd64 (1.3.9-1) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.374 Setting up cmake-data (3.16.3-1ubuntu1.20.04.1) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.393 Setting up libjsoncpp1:amd64 (1.7.4-3.1ubuntu2) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.404 Setting up cmake (3.16.3-1ubuntu1.20.04.1) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:06 -0500 | #7 8.416 Processing triggers for libc-bin (2.31-0ubuntu9.9) ... |   |   |  
Oct 09 2023 21:02:06 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #7 DONE 9.4s |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 [ 4/17] RUN R --no-save -e "options(repos = structure(c(CRAN = 'https://cloud.r-project.org/')));" |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.317 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.319 |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.473 > options(repos = structure(c(CRAN = 'https://cloud.r-project.org/'))); |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.473 > |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 0.473 > |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #8 DONE 0.5s |   |   |  
Oct 09 2023 21:02:07 -0500 |   |   |   |  
Oct 09 2023 21:02:07 -0500 | #9 [ 5/17] RUN R --no-save -e "remotes::install_github('cvarrichio/rowr')" |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.188 |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.280 > remotes::install_github('cvarrichio/rowr') |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:08 -0500 | #9 0.833 Downloading GitHub repo cvarrichio/rowr@HEAD |   |   |  
Oct 09 2023 21:02:08 -0500 |   |   |   |  
Oct 09 2023 21:02:10 -0500 | #9 2.900 Running `R CMD build`... |   |   |  
Oct 09 2023 21:02:10 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * checking for file ‘/tmp/Rtmpl7616h/remotes17d84d4b5/cvarrichio-rowr-8931f02/DESCRIPTION’ ... OK |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * preparing ‘rowr’: |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * checking DESCRIPTION meta-information ... OK |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * checking for LF line-endings in source and make files and shell scripts |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * checking for empty or unneeded directories |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 Omitted ‘LazyData’ from DESCRIPTION |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.212 * building ‘rowr_1.1.3.tar.gz’ |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.217 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.217 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.469 * installing *source* package ‘rowr’ ... |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.470 ** using staged installation |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.490 ** R |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.494 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.822 ** help |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.861 *** installing help indices |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:11 -0500 | #9 3.901 ** building package indices |   |   |  
Oct 09 2023 21:02:11 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.161 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.359 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.545 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.545 * DONE (rowr) |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.554 > |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 4.554 > |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #9 DONE 4.6s |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 [ 6/17] RUN R --no-save -e "install.packages('devtools', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.166 |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.266 > install.packages('devtools', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.270 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:12 -0500 | #10 0.270 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:12 -0500 |   |   |   |  
Oct 09 2023 21:02:13 -0500 | #10 1.259 trying URL 'https://cloud.r-project.org/src/contrib/devtools_2.4.5.tar.gz' |   |   |  
Oct 09 2023 21:02:13 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.377 Content type 'application/x-gzip' length 374718 bytes (365 KB) |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.377 ================================================== |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.380 downloaded 365 KB |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.380 |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.828 * installing *source* package ‘devtools’ ... |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.835 ** package ‘devtools’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.864 ** using staged installation |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.896 ** R |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.913 ** inst |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:14 -0500 | #10 1.914 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:14 -0500 |   |   |   |  
Oct 09 2023 21:02:16 -0500 | #10 4.379 ** help |   |   |  
Oct 09 2023 21:02:16 -0500 |   |   |   |  
Oct 09 2023 21:02:17 -0500 | #10 4.493 *** installing help indices |   |   |  
Oct 09 2023 21:02:17 -0500 |   |   |   |  
Oct 09 2023 21:02:17 -0500 | #10 4.574 *** copying figures |   |   |  
Oct 09 2023 21:02:17 -0500 |   |   |   |  
Oct 09 2023 21:02:17 -0500 | #10 4.575 ** building package indices |   |   |  
Oct 09 2023 21:02:17 -0500 |   |   |   |  
Oct 09 2023 21:02:17 -0500 | #10 4.870 ** installing vignettes |   |   |  
Oct 09 2023 21:02:17 -0500 |   |   |   |  
Oct 09 2023 21:02:17 -0500 | #10 4.878 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:17 -0500 |   |   |   |  
Oct 09 2023 21:02:18 -0500 | #10 6.105 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:18 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.208 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.211 * DONE (devtools) |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.223 |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.223 The downloaded source packages are in |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.223 	‘/tmp/RtmpHZ9zgj/downloaded_packages’ |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.223 > |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 7.223 > |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #10 DONE 7.3s |   |   |  
Oct 09 2023 21:02:19 -0500 |   |   |   |  
Oct 09 2023 21:02:19 -0500 | #11 [ 7/17] RUN R --no-save -e "devtools::install_version('gridExtra', version = '2.3', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.166 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.167 |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:20 -0500 | #11 0.269 > devtools::install_version('gridExtra', version = '2.3', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:20 -0500 |   |   |   |  
Oct 09 2023 21:02:22 -0500 | #11 2.166 Downloading package from url: https://cloud.r-project.org/src/contrib/gridExtra_2.3.tar.gz |   |   |  
Oct 09 2023 21:02:22 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.257 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.257 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.468 * installing *source* package ‘gridExtra’ ... |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.473 ** package ‘gridExtra’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.473 ** using staged installation |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.489 ** R |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.493 ** inst |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 3.496 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:23 -0500 | #11 4.118 ** help |   |   |  
Oct 09 2023 21:02:23 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.147 *** installing help indices |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.168 ** building package indices |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.402 ** installing vignettes |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.408 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.621 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.843 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.845 * DONE (gridExtra) |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.858 > |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 4.858 > |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #11 DONE 4.9s |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 [ 8/17] RUN R --no-save -e "devtools::install_version('aws.s3', version = '0.3.21', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:24 -0500 | #12 0.155 |   |   |  
Oct 09 2023 21:02:24 -0500 |   |   |   |  
Oct 09 2023 21:02:25 -0500 | #12 0.252 > devtools::install_version('aws.s3', version = '0.3.21', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:25 -0500 |   |   |   |  
Oct 09 2023 21:02:26 -0500 | #12 2.142 Downloading package from url: https://cloud.r-project.org/src/contrib/aws.s3_0.3.21.tar.gz |   |   |  
Oct 09 2023 21:02:26 -0500 |   |   |   |  
Oct 09 2023 21:02:27 -0500 | #12 3.093 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:27 -0500 |   |   |   |  
Oct 09 2023 21:02:27 -0500 | #12 3.093 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:27 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.261 ERROR: dependency ‘aws.signature’ is not available for package ‘aws.s3’ |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.262 * removing ‘/usr/local/lib/R/site-library/aws.s3’ |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.270 Warning message: |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.270 In i.p(...) : |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.270   installation of package ‘/tmp/RtmpvjJPSh/remotes12c656c08/aws.s3’ had non-zero exit status |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.270 > |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 3.270 > |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #12 DONE 3.3s |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 [ 9/17] RUN R --no-save -e "devtools::install_version('dplyr', version = '1.0.2', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.167 |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:28 -0500 | #13 0.270 > devtools::install_version('dplyr', version = '1.0.2', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:28 -0500 |   |   |   |  
Oct 09 2023 21:02:31 -0500 | #13 3.407 Downloading package from url: https://cloud.r-project.org/src/contrib/Archive/dplyr/dplyr_1.0.2.tar.gz |   |   |  
Oct 09 2023 21:02:31 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.200 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.200 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.464 * installing *source* package ‘dplyr’ ... |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.519 ** package ‘dplyr’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.581 ** using staged installation |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.606 ** libs |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:33 -0500 | #13 5.612 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c filter.cpp -o filter.o |   |   |  
Oct 09 2023 21:02:33 -0500 |   |   |   |  
Oct 09 2023 21:02:34 -0500 | #13 6.118 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c funs.cpp -o funs.o |   |   |  
Oct 09 2023 21:02:34 -0500 |   |   |   |  
Oct 09 2023 21:02:34 -0500 | #13 6.291 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c group_by.cpp -o group_by.o |   |   |  
Oct 09 2023 21:02:34 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 6.960 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c group_data.cpp -o group_data.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 7.125 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c imports.cpp -o imports.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 7.256 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c init.cpp -o init.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 7.440 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c mutate.cpp -o mutate.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 7.598 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c slice.cpp -o slice.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:35 -0500 | #13 7.761 g++ -std=gnu++14 -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c summarise.cpp -o summarise.o |   |   |  
Oct 09 2023 21:02:35 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 7.968 g++ -std=gnu++14 -shared -L/usr/lib/R/lib -Wl,-Bsymbolic-functions -Wl,-z,relro -o dplyr.so filter.o funs.o group_by.o group_data.o imports.o init.o mutate.o slice.o summarise.o -L/usr/lib/R/lib -lR |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.055 installing to /usr/local/lib/R/site-library/00LOCK-dplyr/00new/dplyr/libs |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.058 ** R |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.178 ** data |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.179 *** moving datasets to lazyload DB |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.284 ** inst |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:36 -0500 | #13 8.301 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:36 -0500 |   |   |   |  
Oct 09 2023 21:02:41 -0500 | #13 13.76 ** help |   |   |  
Oct 09 2023 21:02:41 -0500 |   |   |   |  
Oct 09 2023 21:02:42 -0500 | #13 14.48 *** installing help indices |   |   |  
Oct 09 2023 21:02:42 -0500 |   |   |   |  
Oct 09 2023 21:02:42 -0500 | #13 14.67 *** copying figures |   |   |  
Oct 09 2023 21:02:42 -0500 |   |   |   |  
Oct 09 2023 21:02:42 -0500 | #13 14.67 ** building package indices |   |   |  
Oct 09 2023 21:02:42 -0500 |   |   |   |  
Oct 09 2023 21:02:43 -0500 | #13 15.10 ** installing vignettes |   |   |  
Oct 09 2023 21:02:43 -0500 |   |   |   |  
Oct 09 2023 21:02:43 -0500 | #13 15.11 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:43 -0500 |   |   |   |  
Oct 09 2023 21:02:43 -0500 | #13 15.80 ** checking absolute paths in shared objects and dynamic libraries |   |   |  
Oct 09 2023 21:02:43 -0500 |   |   |   |  
Oct 09 2023 21:02:43 -0500 | #13 15.81 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:43 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #13 16.61 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:44 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #13 16.62 * DONE (dplyr) |   |   |  
Oct 09 2023 21:02:44 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #13 16.64 > |   |   |  
Oct 09 2023 21:02:44 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #13 16.64 > |   |   |  
Oct 09 2023 21:02:44 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #13 DONE 16.7s |   |   |  
Oct 09 2023 21:02:44 -0500 |   |   |   |  
Oct 09 2023 21:02:44 -0500 | #14 [10/17] RUN R --no-save -e "devtools::install_version('tinytex', version = '0.26', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.219 |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:45 -0500 | #14 0.313 > devtools::install_version('tinytex', version = '0.26', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:45 -0500 |   |   |   |  
Oct 09 2023 21:02:47 -0500 | #14 3.073 Downloading package from url: https://cloud.r-project.org/src/contrib/Archive/tinytex/tinytex_0.26.tar.gz |   |   |  
Oct 09 2023 21:02:47 -0500 |   |   |   |  
Oct 09 2023 21:02:48 -0500 | #14 4.213 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:48 -0500 |   |   |   |  
Oct 09 2023 21:02:48 -0500 | #14 4.213 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:48 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.411 * installing *source* package ‘tinytex’ ... |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.412 ** package ‘tinytex’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.432 ** using staged installation |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.447 ** R |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.455 ** inst |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 4.456 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 5.189 ** help |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:49 -0500 | #14 5.221 *** installing help indices |   |   |  
Oct 09 2023 21:02:49 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.246 ** building package indices |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.454 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.649 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.888 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.889 * DONE (tinytex) |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.900 > |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 5.900 > |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #14 DONE 5.9s |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 [11/17] RUN R --no-save -e "devtools::install_version('tidyverse', version = '1.2.1', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.171 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.172 |   |   |  
Oct 09 2023 21:02:50 -0500 |   |   |   |  
Oct 09 2023 21:02:50 -0500 | #15 0.277 > |   |   |  
Oct 09 2023 21:02:51 -0500 | devtools::install_version('tidyverse', version = '1.2.1', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:51 -0500 |   |   |   |  
Oct 09 2023 21:02:53 -0500 | #15 3.081 Downloading package from url: https://cloud.r-project.org/src/contrib/Archive/tidyverse/tidyverse_1.2.1.tar.gz |   |   |  
Oct 09 2023 21:02:53 -0500 |   |   |   |  
Oct 09 2023 21:02:54 -0500 | #15 4.203 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:02:54 -0500 |   |   |   |  
Oct 09 2023 21:02:54 -0500 | #15 4.203 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:02:54 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.430 * installing *source* package ‘tidyverse’ ... |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.431 ** package ‘tidyverse’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.459 ** using staged installation |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.487 ** R |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.496 ** inst |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:55 -0500 | #15 4.497 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:02:55 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.952 [0;1;31mSystem has not been booted with systemd as init system (PID 1). Can't operate.[0m |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.952 [0;1;31mFailed to create bus connection: Host is down[0m |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.952 Warning in system("timedatectl", intern = TRUE) : |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.952   running command 'timedatectl' had status 1 |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.952 ** help |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.969 *** installing help indices |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.987 *** copying figures |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 5.987 ** building package indices |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 6.191 ** installing vignettes |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:56 -0500 | #15 6.196 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:02:56 -0500 |   |   |   |  
Oct 09 2023 21:02:58 -0500 | #15 7.412 [0;1;31mSystem has not been booted with systemd as init system (PID 1). Can't operate.[0m |   |   |  
Oct 09 2023 21:02:58 -0500 |   |   |   |  
Oct 09 2023 21:02:58 -0500 | #15 7.412 [0;1;31mFailed to create bus connection: Host is down[0m |   |   |  
Oct 09 2023 21:02:58 -0500 |   |   |   |  
Oct 09 2023 21:02:58 -0500 | #15 7.412 Warning in system("timedatectl", intern = TRUE) : |   |   |  
Oct 09 2023 21:02:58 -0500 |   |   |   |  
Oct 09 2023 21:02:58 -0500 | #15 7.412   running command 'timedatectl' had status 1 |   |   |  
Oct 09 2023 21:02:58 -0500 |   |   |   |  
Oct 09 2023 21:02:58 -0500 | #15 7.415 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:02:58 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.745 [0;1;31mSystem has not been booted with systemd as init system (PID 1). Can't operate.[0m |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.745 [0;1;31mFailed to create bus connection: Host is down[0m |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.745 Warning in system("timedatectl", intern = TRUE) : |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.745   running command 'timedatectl' had status 1 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.745 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.746 * DONE (tidyverse) |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.759 > |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 8.760 > |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #15 DONE 8.8s |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 [12/17] RUN R --no-save -e "devtools::install_version('ggpubr', version = '0.4.0', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.156 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.157 |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:02:59 -0500 | #16 0.255 > devtools::install_version('ggpubr', version = '0.4.0', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:02:59 -0500 |   |   |   |  
Oct 09 2023 21:03:02 -0500 | #16 3.101 Downloading package from url: https://cloud.r-project.org/src/contrib/Archive/ggpubr/ggpubr_0.4.0.tar.gz |   |   |  
Oct 09 2023 21:03:02 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.282 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.282 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.505 ERROR: dependencies ‘ggrepel’, ‘ggsci’, ‘cowplot’, ‘ggsignif’, ‘polynom’, ‘rstatix’ are not available for package ‘ggpubr’ |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.505 * removing ‘/usr/local/lib/R/site-library/ggpubr’ |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.516 Warning message: |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.516 In i.p(...) : |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.516   installation of package ‘/tmp/Rtmpq5vN5e/remotes15826140b/ggpubr’ had non-zero exit status |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.516 > |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 4.516 > |   |   |  
Oct 09 2023 21:03:03 -0500 |   |   |   |  
Oct 09 2023 21:03:03 -0500 | #16 DONE 4.5s |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 [13/17] RUN R --no-save -e "devtools::install_version('kableExtra', version = '1.2.1', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.166 |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:04 -0500 | #17 0.272 > devtools::install_version('kableExtra', version = '1.2.1', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:03:04 -0500 |   |   |   |  
Oct 09 2023 21:03:06 -0500 | #17 2.903 Downloading package from url: https://cloud.r-project.org/src/contrib/Archive/kableExtra/kableExtra_1.2.1.tar.gz |   |   |  
Oct 09 2023 21:03:06 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.179 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.179 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.409 ERROR: dependency ‘webshot’ is not available for package ‘kableExtra’ |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.409 * removing ‘/usr/local/lib/R/site-library/kableExtra’ |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.418 Warning message: |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.418 In i.p(...) : |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.418   installation of package ‘/tmp/Rtmpc21eMh/remotes16200d33b/kableExtra’ had non-zero exit status |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.418 > |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 4.418 > |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #17 DONE 4.5s |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 [14/17] RUN R --no-save -e "devtools::install_version('rmarkdown', version = '2.25', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.181 |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:08 -0500 | #18 0.281 > devtools::install_version('rmarkdown', version = '2.25', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:03:08 -0500 |   |   |   |  
Oct 09 2023 21:03:10 -0500 | #18 2.037 Downloading package from url: https://cloud.r-project.org/src/contrib/rmarkdown_2.25.tar.gz |   |   |  
Oct 09 2023 21:03:10 -0500 |   |   |   |  
Oct 09 2023 21:03:11 -0500 | #18 3.147 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:03:11 -0500 |   |   |   |  
Oct 09 2023 21:03:11 -0500 | #18 3.147 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:03:11 -0500 |   |   |   |  
Oct 09 2023 21:03:11 -0500 | #18 3.371 * installing *source* package ‘rmarkdown’ ... |   |   |  
Oct 09 2023 21:03:11 -0500 |   |   |   |  
Oct 09 2023 21:03:11 -0500 | #18 3.398 ** package ‘rmarkdown’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:03:11 -0500 |   |   |   |  
Oct 09 2023 21:03:12 -0500 | #18 3.679 ** using staged installation |   |   |  
Oct 09 2023 21:03:12 -0500 |   |   |   |  
Oct 09 2023 21:03:12 -0500 | #18 3.720 ** R |   |   |  
Oct 09 2023 21:03:12 -0500 |   |   |   |  
Oct 09 2023 21:03:12 -0500 | #18 3.772 ** inst |   |   |  
Oct 09 2023 21:03:12 -0500 |   |   |   |  
Oct 09 2023 21:03:12 -0500 | #18 3.795 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:03:12 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 7.578 ** help |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 7.826 *** installing help indices |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 7.996 *** copying figures |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 7.997 ** building package indices |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 8.327 ** installing vignettes |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:16 -0500 | #18 8.336 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:03:16 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 8.723 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 9.197 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 9.204 * DONE (rmarkdown) |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 9.236 > |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 9.236 > |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #18 DONE 9.3s |   |   |  
Oct 09 2023 21:03:17 -0500 |   |   |   |  
Oct 09 2023 21:03:17 -0500 | #19 [15/17] RUN R --no-save -e "devtools::install_version('xfun', version = '0.40', upgrade = 'never', dependencies = FALSE)" |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 R version 4.2.2 Patched (2022-11-10 r83330) -- "Innocent and Trusting" |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Copyright (C) 2022 The R Foundation for Statistical Computing |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Platform: x86_64-pc-linux-gnu (64-bit) |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 R is free software and comes with ABSOLUTELY NO WARRANTY. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 You are welcome to redistribute it under certain conditions. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Type 'license()' or 'licence()' for distribution details. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182   Natural language support but running in an English locale |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 R is a collaborative project with many contributors. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Type 'contributors()' for more information and |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 'citation()' on how to cite R or R packages in publications. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Type 'demo()' for some demos, 'help()' for on-line help, or |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 'help.start()' for an HTML browser interface to help. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 Type 'q()' to quit R. |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.182 |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:18 -0500 | #19 0.288 > devtools::install_version('xfun', version = '0.40', upgrade = 'never', dependencies = FALSE) |   |   |  
Oct 09 2023 21:03:18 -0500 |   |   |   |  
Oct 09 2023 21:03:19 -0500 | #19 2.209 Downloading package from url: https://cloud.r-project.org/src/contrib/xfun_0.40.tar.gz |   |   |  
Oct 09 2023 21:03:19 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.485 Installing package into ‘/usr/local/lib/R/site-library’ |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.485 (as ‘lib’ is unspecified) |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.710 * installing *source* package ‘xfun’ ... |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.713 ** package ‘xfun’ successfully unpacked and MD5 sums checked |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.739 ** using staged installation |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.760 ** libs |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.765 gcc -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c base64.c -o base64.o |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.902 gcc -I"/usr/share/R/include" -DNDEBUG      -fpic  -g -O2 -fdebug-prefix-map=/build/r-base-a3XuZ5/r-base-4.2.2.20221110=. -fstack-protector-strong -Wformat -Werror=format-security -Wdate-time -D_FORTIFY_SOURCE=2  -c init.c -o init.o |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.954 gcc -shared -L/usr/lib/R/lib -Wl,-Bsymbolic-functions -Wl,-z,relro -o xfun.so base64.o init.o -L/usr/lib/R/lib -lR |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.977 installing to /usr/local/lib/R/site-library/00LOCK-xfun/00new/xfun/libs |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 3.979 ** R |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 4.007 ** inst |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:21 -0500 | #19 4.009 ** byte-compile and prepare package for lazy loading |   |   |  
Oct 09 2023 21:03:21 -0500 |   |   |   |  
Oct 09 2023 21:03:23 -0500 | #19 5.807 ** help |   |   |  
Oct 09 2023 21:03:23 -0500 |   |   |   |  
Oct 09 2023 21:03:23 -0500 | #19 5.979 *** installing help indices |   |   |  
Oct 09 2023 21:03:23 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.106 ** building package indices |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.465 ** installing vignettes |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.471 ** testing if installed package can be loaded from temporary location |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.666 ** checking absolute paths in shared objects and dynamic libraries |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.678 ** testing if installed package can be loaded from final location |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.917 ** testing if installed package keeps a record of temporary installation path |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.920 * DONE (xfun) |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.935 > |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 6.935 > |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #19 DONE 7.0s |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #20 [16/17] RUN echo "Main Dockerfile finished" |   |   |  
Oct 09 2023 21:03:24 -0500 | #20 0.079 Main Dockerfile finished |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #20 DONE 0.1s |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #21 [17/17] ADD files / |   |   |  
Oct 09 2023 21:03:24 -0500 | #21 DONE 0.0s |   |   |  
Oct 09 2023 21:03:24 -0500 |   |   |   |  
Oct 09 2023 21:03:24 -0500 | #22 exporting to image |   |   |  
Oct 09 2023 21:03:24 -0500 | #22 exporting layers |   |   |  
Oct 09 2023 21:03:29 -0500 | #22 exporting layers 4.8s done |   |   |  
Oct 09 2023 21:03:29 -0500 | #22 exporting manifest sha256:c55e7eb10eaec792fbfbe9b5a1267b85776cde45f8be727f49145d3ca57400d6 0.0s done |   |   |  
Oct 09 2023 21:03:29 -0500 | #22 exporting config sha256:f7db573bfcd0e56efd086f0d7b320ba98ac5c31b198a6758a1597a1c4a47d315 0.0s done |   |   |  
Oct 09 2023 21:03:29 -0500 | #22 pushing layers |   |   |  
Oct 09 2023 21:03:39 -0500 | #22 pushing layers 9.8s done |   |   |  
Oct 09 2023 21:03:39 -0500 | #22 pushing manifest for 100.97.188.95:5000/dominodatalab/environment:6524b05d56af3a46ee9c5c5e-2@sha256:c55e7eb10eaec792fbfbe9b5a1267b85776cde45f8be727f49145d3ca57400d6 |   |   |  
Oct 09 2023 21:03:40 -0500 | Solve complete |   |   |  
Oct 09 2023 21:03:40 -0500 | #22 pushing manifest for 100.97.188.95:5000/dominodatalab/environment:6524b05d56af3a46ee9c5c5e-2@sha256:c55e7eb10eaec792fbfbe9b5a1267b85776cde45f8be727f49145d3ca57400d6 0.8s done |   |   |  
Oct 09 2023 21:03:40 -0500 | #22 DONE 15.5s

<!--EndFragment-->
</body>
</html>