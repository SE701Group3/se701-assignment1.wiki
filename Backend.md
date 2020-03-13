#  Prerequisites
Please have the following software installed on your computer before following any further steps

**[NodeJS](https://nodejs.org/en/)**: Used to run our Javascript code. Note that you'll need a newer version of NodeJS (recommended v12+).

**[MongoDB](https://docs.mongodb.com/manual/administration/install-community/)**: A NoSQL database that the application uses. Please follow all the instructions in the link provided for your specific OS.

# Running backend locally
1. Navigate into `se701-assignment/server` in your terminal
2. Run `npm install` to install the dependencies for this project
3. Start the MongoDB database locally. You can find instructions on their website for [Windows](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/#run-mongodb-community-edition), [Mac](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-os-x/#run-mongodb-community-edition) and [Linux](https://docs.mongodb.com/manual/administration/install-on-linux/)
4. In a separate terminal tab to where you started MongoDB, run `npm run start`
5. If everything is successful, you should see the following message 🎉🎉

   ![](https://i.imgur.com/VrzbExm.png)

Note: You can test any of the API endpoints using a tool like [Postman](https://www.postman.com/) or [cURL](https://curl.haxx.se/)
