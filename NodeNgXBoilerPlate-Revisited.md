 A. Initial Notes

   1. This is based on
      - https://itnext.io/a-new-and-better-mvc-pattern-for-node-express-478a95b09155
      - https://github.com/TaylorAckley/NodeNgXBoilerPlate

   2. Initial file locations in app1 that are not in repository
      ```
      path.join(    __dirname,  '../../client/dist' )
      path.join(    __dirname,  '../../client/dist/index.html' )
      path.resolve( __dirname,  '../../ssl/private.key' )
      path.resolve( __dirname,  '../../ssl/mysampleapp.crt' )
      require(      __dirname + '../../api/node_modules/...' )
      require(      __dirname + '../../client/node_modules/...' )
      ```

 B. Setup tasks

   1. Confirm that OpenSSL is installed: ``` openssl version```.  If not, it comes with Git for Windows, which provides a complete Linux bash shell for Windows, or you can go to this URL, https://www.xolphin.com/support/OpenSSL/OpenSSL_-_Installation_under_Windows, which has pretty good set of instructions.

   2. Create certificates into ./ssl.  Make sure to enter a Common Name of: localhost
      ```
      $ openssl req -nodes -new -x509 -keyout ./ssl/private.key -out ./ssl/mysampleapp.crt
          Country Name (2 letter code) [AU]:US
          State or Province Name (full name) [Some-State]:
          Locality Name (eg, city) []:
          Organization Name (eg, company) [Internet Widgits Pty Ltd]:
          Organizational Unit Name (eg, section) []:
          Common Name (e.g. server FQDN or YOUR name) []:localhost
          Email Address []:
      ```
   3. Run NPM installs
      ```
      $ cd ./api
      $ npm install
      $ cd ./client
      $ npm install
      ```
   4. Enter keys and secrets into three files shown below.  You may also want to change all occurances of 'mysampleapp' to a name of your choice.
      ```
      $ nano app1/api/.env

        MONGODB_URI=mongodb://localhost:27017/sampleapp
        EMAIL_FROM=mysampleapp@mysampleapp.com

        AWS_ACCESS_KEY_ID=
        AWS_SECRET_ACCESS_KEY=
        AWS_BUCKET_NAME=mysampleapp
        AWS_BUCKET=mysampleappv2
        AWS_REGION=us-west-2

        TOKEN_SECRET=xxxxxxx
        FACEBOOK_APPID=
        FACEBOOK_SECRET=
        GOOGLE_CLIENTID=
        GOOGLE_SECRET=
        GITHUB_CLIENTID=
        GITHUB_SECRET=
        LINKEDIN_CLIENTID=
        LINKEDIN_SECRET=
        MAILGUN_API=key-af37e...a947a
        MAILGUN_DOMAIN=sandbox4a7fa...54fed.mailgun.org
        CONTENTFUL_API=
        CONTENTFUL_SPACE=

      $ nano ./app1/client/src/environments/environment.stage.ts
      $ nano ./app1/client/src/environments/environment.ts

        title: 'mysampleapp',

        ghClientId: '',
        liClientId: '',
        fbClientId: '',
        gClientId: '',

        return `${this.protocol}mysampleappstage.herokuapp.com`;
        return `${this.protocol}v2mysampleappstage.herokuapp.com`;

      $ nano app1/api/db/scripts/admin.script.js

        User.findOne({'profile.email': 'mysampleapp@mysampleapp.com' })
        .then(user => {
          if (!user) {
            user = new User({
              'profile.email': 'mysampleapp@mysampleapp.com',
              'profile.firstName': 'Scormify',
              'profile.lastName': 'Admin',
              'profile.company': 'Knowledge Anywhere',
              'profile.jobRole': 'Make things scormy',
               password: 'Noble64',
              'status.confirmed': true,
               role: 'ADMIN'
               });
            user.save();
          }
        })
      ```

   5. Confirm that Mongo DB is installed: mongod --version.  If not, it can be downloaded at https://www.mongodb.com/download-center/community.  After installing version 4.0, create a folder, /data/db.  Then in the DOS shell, create a path to the MongoDB folder.  This may now work if the new PATH will be more than 1024 characters. An alternative is to create a batch file and a shell script in a location already in the PATH.
      ```
      $ mkdir /C/data
      $ mkdir /C/data/db
      $ SETX PATH "%PATH%;C:\Program Files\MongoDB\Server\4.0\bin\" /M
      $ nano /C/home/_0/cmds/mongod.cmd
          @echo off
          "C:\Program Files\MongoDB\Server\4.0\bin\mongod.exe"  %*
      $ nano /C/home/_0/bin/mongod
          #!/bin/bash
          "/C/home/_0/cmds/mongod.cmd"  "$@"
       ```
   6. Start the db, server and client scripts
      ```
      $ mongod
      $ cd api; npm start
      $ cd ../client; npm start

 C. Issues

   1. In order for the `api` app to run at all, then following had to be installed
    - `Python v3.7.4` (not sure about this, since bcrypt@2.0 didn't need to be compiled)
    - `NPM install node-pre-gyp` (again not sure if it's only needed to compile bcrypt@1.0.3)
    - `NPM install ajv@5.5`
    - `NPM install bcrypt@2.0`

   1. The script, `api/lib/helpers/mail.class.js`, uses the NPM module, `Mailer`.  If the variables, `MAILGUN_API` and `MAILGUN_DOMAIN`, are not set in the `.env` file, the server script, `api/lib/api-server.js` (called by `api/index.js`) will fail.  So you have to create an account at http://mailgun.com, which I did and eventually assigned the two variables to
      ```
        MAILGUN_API=key-af37e...a947a
        MAILGUN_DOMAIN=sandbox4a7fa...54fed.mailgun.org
      ```
   - The `MAILGUN_API` key above (50 chars) is longer than the one they sent me (the last 17 chars) in an initial email. I found it on the Dashboard, under Settings -> API Security.  The `MAILGUN_DOMAIN`, I gather can either be a "custom domain", i.e. my domain that allows me to send emails to "all my contacts", or their `MAILGUN_DOMAIN` at "sandbox`{Key}`.mailgun.org" that only allows me to send to "authorized recipients", whoever they are.

  2. If you want to debug an individual script from within VSCode, the variables in `.env` have to get read into a `config` variable by a script, `./api/lib/config.js`. This is done by something called `Foreman for Node` that is used by the `./api` NPM start script, `nf start` which in turn is dependent on a `Procfile`.  Perhpaps using the NPM module, `DotEnv` would be a better method of moving variable in the `.env` file into Node's `process.env` object.

     I wrote my own function, `JPTS.getENV( __dirname )` that I originally put into mode_modules, but NPM kept erasing it.  So I put it in `../../../_3/JPTs`.
     ```
     api/lib/config.js[6]  if (!p.ENVIRONMENT) { require( '../../../_3/JPTs/JPTs.js' ).addENV( __dirname ) }
     ```
  3. My first goal was to run the script, `api/lib/utilities`, but this failed to load, `./helpers/fs.class`.  So I commented it out along with three other missing scripts:
     ```
     api/lib/utilities[ 5]      // const FSHelper = require( './helpers/fs.class' )
     api/db/run-scripts.js[ 8]  // require('./scripts/styles.script');
     api/db/run-scripts.js[10]  // require('./scripts/object-types.script');
     api/db/run-scripts.js[14]  // require('./scripts/templates.script');
     ```

  4. My next obstacle is that the Mongoose `ApiKey` is empty.  The object, `schema`, seems to be correctly pobulated, but since I don't know what keys are required by Mongo DB, some assitance here would be nice.
     The code fails when trying to do `ApiKey.find( )`.
     ```
       api\lib\models\api-key.model.js[36]  module.exports = mongoose.model( 'ApiKey', schema );

     > console.log( require( 'util').inspect( mongoose.model( 'ApiKey', schema )(), { depth: 9 }) )

         { client_id: 'SYzHukz5S',
           client_secret: '2c5107526e9049e301709',
           origins: [],
          _id: 5d2dcaf578799e4890a32bb0
          }

       api\lib\origins-cache.js[12]  cache.set => new Promise => ApiKey.find()...

           TypeError: ApiKey.find is not a function

       ```



