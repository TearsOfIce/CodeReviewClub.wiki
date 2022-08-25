As the final app will likely be self-hosted and in no way a publicly accessible webapp, the user management will be rudimentary. I guess that you wrote tons of login & register pages in your career, one more or one less will make no difference, I think.

Specifications:

- in order to login into the app, the user must provide a login / password in a login form.
- there is no register page
- there will be a "forgot credentials" page later
- the credentials will be stored in a database (where you find it the most relevant) and the password shall be hashed, with the algorithm of your choice, or even better: encrypted, still with the algorithm of your choice. How you manage the encryption / decryption key is up to you
- there will be only one user to manage
- the database choice is up to you, you can even use NoSQL or in-memory databases if you don't mind losing all your data on a regular basis. Your choice.
- you will have to feed the database by hand with the credentials of the only user. You will be peer-reviewed on the efficiency of this process, too