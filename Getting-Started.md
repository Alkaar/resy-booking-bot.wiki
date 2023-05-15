# Table of Contents
1. [Downloading the Code](#downloading-the-code)
2. [Setting Up the Bot](#setting-up-the-bot)
   1. [IDE](#setting-up-the-bot-ide)
      1. [Troubleshooting](#setting-up-the-bot-troubleshooting)
   2. [sbt](#setting-up-the-bot-sbt)
3. [Configuring the resyConfig.conf File](#configuring-the-resyconfig-conf-file)
   1. [Basic resyConfig.conf Setup](#basic-resyconfig-conf-setup)
   2. [Determining table-type](#determing-table-type)
4. [Last Minute Flight Check](#last-minute-flight-check)
5. [Running the Bot](#running-the-bot)
   1. [IDE](#running-the-bot-ide)
   2. [sbt](#running-the-bot-sbt)

# 1. Downloading the Code 💻 <a name="downloading-the-code"></a>

There are two main ways to download the code, via the git command line or the GitHub website. This is already well documented on the web so I will simply point to those resources here.
* Via GitHub command line 
  * First you need to install the git command line tool - [Install Git](https://github.com/git-guides/install-git)
  * Then you can follow the instructions for downloading the code via the command line - [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
* Via the GitHub website - [Downloading source code archives](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives#downloading-source-code-archives)

Downloading the code via the GitHub website is the easiest way to do it. Using git command line is the preferred way but requires more steps and is for more advanced users.

# 2. Setting Up the Bot 🚧 <a name="setting-up-the-bot"></a>

There are two common ways to set up the bot. Using an IDE or `I`ntegrated `D`evelopment `E`nvironment or using sbt. Setting up the IDE takes more effort but is easier to work with. sbt is faster to get it up and running but harder to work with. I would recommend setting up the IDE but if you are brand new to coding and you just want to get it up and running as quickly as possible, you may want to try the sbt route.

## IDE <a name="setting-up-the-bot-ide"></a>

[IntelliJ](https://www.jetbrains.com/idea/) is a popular IDE for programmers. There are many flavors out there but we will use this one as an example on a Mac but you can also download it for Windows and Linux as well.

After you have [downloaded](https://www.jetbrains.com/idea/download/) and installed IntelliJ, you should open it and open up the parent path of where you downloaded the code.

![IntelliJ Open Project](https://user-images.githubusercontent.com/6472561/233794957-d081310c-9750-4519-af85-829e1296220e.png)

Optional: You may see the following prompt on your screen. Click `Enable`. This formats the code to be in a more readable format.

![Scalafmt](https://github.com/Alkaar/resy-booking-bot/assets/6472561/855345f2-c8ff-4235-ba3c-9efe28d5824e)

On the top right-hand side, you should see the words `sbt` sideways. Click this. It will open up another window. Click the button farthest to the left with two arrows circling each other <img width="20" alt="Reload" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/4e5107a1-dc95-48ff-bf46-05e9c92a2232">. This will load your project and download all library dependencies.

You should be ready to go after completing the above steps.

### Troubleshooting 🛠️ <a name="setting-up-the-bot-troubleshooting"></a>

**1. Cannot determine Java VM executable in current project's SDK**

Your Java version is not set correctly. Go to `File` ➡️ `Project Structure...` and set the proper Java Version. The highest version you have should be sufficient.
<img width="777" alt="Java Version" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/b92be82d-b205-4fe9-8987-ac1583013fa5">

**2. Folder hierarchy incorrect on the left-hand side**

Sometimes the project doesn't load up correctly and can look like the screenshot below.

<img width="217" alt="Bad Folder Structure" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/beb2de20-3eed-4158-934a-aa34e7cdb6bc">

Below is an example of how the folder hierarchy should look like. **Note that the Scala folder is blue.**

![Correct Folder Structure](https://github.com/Alkaar/resy-booking-bot/assets/6472561/426d73d7-e26e-4940-9b2f-528c98cfcf1f)

To fix this, go to `File` ➡️ `Project Structure...` and then select `Modules`. Depending on what you see on the right you may have to create or import a new module. Below is a screenshot of what you ultimately want to see.

![Project Structure](https://github.com/Alkaar/resy-booking-bot/assets/6472561/a26444e2-b961-45bc-8c4d-a5ac36b0e707)

## sbt <a name="setting-up-the-bot-sbt"></a>

[sbt](https://www.scala-sbt.org/) is a build tool for Scala. It allows you to work with your Scala project completely in the command line.

Navigate to the root directory of the code that you downloaded. Run `sbt`, then run `compile`. If was able to run successfully without error, then you're done!

# 3. Configuring the `resyConfig.conf` File 📝 <a name="configuring-the-resyconfig-conf-file"></a>

The `resyConfig.conf` needs to be populated with the specifics of your account, restaurant, reservation preferences, and when for the bot to fire. **Note, you will not need to share any personal information to use this bot!** Some of this information you will provide yourself but some of this you will have to look up. You will need to use your browser's web console to visit Resy for the specific restaurant you want to snipe the reservation at. The web console will help you gather the information you need. Any browser will work, but we will use Chrome's web console in this example which is called `DevTools`. Below is a screenshot of what DevTools looks like.

<img width="1792" alt="Chrome DevTools" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/749daace-133f-4559-b454-e4b2cf198abc">

## Basic `resyConfig.conf` setup <a name="basic-resyconfig-conf-setup"></a>

Open up your Chrome browser and press `F12` which will open up DevTools. Ensure the `Network` tab is selected at the top. Visit the main Resy website for the restaurant you want to snipe the reservation at. You will notice that the DevTools window will start to fill up. In the top left-hand corner is a textbox that says `Filter`. Type the word `find`. Select any row, then select the `Payload` tab. Find the row that shows only a single `venue_id` number. There might be more than one row that has a single `venue_id` number. That's ok, just pick anyone. This row will have all the information you need. See the below screenshot for what it should look like.

<img width="585" alt="find API call" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/3c0aa100-43a2-46c2-975c-ecc8cbbf117e">

Below are the specifics of where to find each piece of information for the `resyConfig.conf` file.

| Field               | Tab     | Where |
|---------------------|---------|-------|
| resyKeys.api-key    | Headers | Below the `Request Headers` section, look for a request header called `x-resy-auth-token`. |
| resyKeys.auth-token | Headers | Below the `Request Headers` section, look for a request header called `Authorization`. You only need the characters after `ResyAPI api_key=`. Drop the double quotes. |
| resDetails.venue-id | Payload | Look for the numeric value right next to `venue_id`. |

## Determining `table-type` <a name="determining-table-type"></a>

Different restaurants have different table-types to pick from. Setting a table-type is optional but if you want more fine-grained control on selecting reservations, here's how you find what table-types are available to choose from. Again, we will use Chrome in this example.

Open up your Chrome browser and press `F12` which will open up DevTools. Ensure the `Network` tab is selected at the top. Visit the main Resy website for the restaurant you want to snipe the reservation at. Select a date with the table type that you would like to snipe. You will notice that the DevTools window will start to fill up. In the top left-hand corner is a textbox that says `Filter`. Type the word `find`. Select any row, then select the `Payload` tab. Find the row that shows only a single `venue_id` number. There might be more than one row that has a single `venue_id` number. That's ok, just pick anyone. Now select the `Response` tab. Copy this entire text to your clipboard. Visit any JSON formatter website such as [jsonformatter.io](https://www.jsonformatter.io/). Paste your clipboard and format the text. In the formatted text, search for a field with the word `"token"`. In the same vicinity of this field you should also see another field called `"type"`. This is the table-type that you can set in the `resDetails.res-time-types` field in your `resyConfig.conf` file. Below is an example of what this looks like.

<img width="609" alt="table-type example" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/daf1d957-adc1-4d13-956f-770a62d3d9f7">

# 4. Last Minute Flight Check ✈️ <a name="last-minute-flight-check"></a>

Be sure you have a credit card associated with your Resy account and that the credit card is not expired or else the bot won't work!

# 5. Running the Bot 🏎️ <a name="running-the-bot"></a>

Depending on which way you set up the bot, you can either run it inside of your IDE or via sbt.

## IDE <a name="running-the-bot-ide"></a>

Again we will use IntelliJ here since it is a popular IDE for programmers. On the top right-hand side of the screen there should be a green arrow facing right <img width="18" alt="IntelliJ Run" src="https://github.com/Alkaar/resy-booking-bot/assets/6472561/775e7dc0-5e23-454b-97c0-026cba680ea9">. Click this, and it will run the bot.

Sometimes, IntelliJ isn't able to auto-create the run config properly. In which case you may have to create it manually. See screenshot below for how it should look like.

![IntelliJ Run Config](https://github.com/Alkaar/resy-booking-bot/assets/6472561/3ccab74e-9fdc-4baa-a6c3-306c2d711577)

## sbt <a name="running-the-bot-sbt"></a>

Type `sbt` to start the sbt instance, then type `run`. It will have some output then bring you back to the sbt prompt. Do not exit out of the sbt prompt as this will kill the bot. The bot is running inside the sbt instance and will wake up at the appropriate time to snipe a reservation.