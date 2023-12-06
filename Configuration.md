Update server/.env file to look like this.

        DB_URL="your-mongodb-url/db-name"
        PORT=3000
        
        DEFAULT_MANAGER_FULLNAME="manager full name"
        DEFAULT_MANAGER_EMAIL="managerEmail@example.com"
        DEFAULT_MANAGER_PASSWORD="password"
        DEFAULT_MANAGER_PHONE_NUMBER="+phone-number"
        
        DEFAULT_ROLES="Manager,DeliveryMan,Client"
        
        MAIL_USERNAME=your mailing email
        MAIL_PASSWORD=the mailing password


  Make sure that you are working in the server directory && Run this command 

      npm run generate:jwt_secret
  two lines will be added to the .env file : 

      JWT_SECRET=9a724f4f6860adq1cf16c70dca4d4381d4acd112dq2157a13a7b0936fd0bdac58c52edkaj134SQuubcc
      JWT_REFRESH=62f13a7dskjc26f58sk2355046ee8szjd698fbHDKf2805d345267f95189ed84a36754c2de349d92332e4