To create a Google Translate API Key you need a paid account on Google Cloud (requires credit card). Luckily, Google offers a [Free Trial](https://console.cloud.google.com/freetrial) where it gives you away $300 in credits. 

This means, as long as you don't exceed that amount you won't have to pay anything. [Check out their pricing](https://cloud.google.com/translate/pricing) to find out how many Language Detections and Translations this is.


## 1. Create a new Project
To create your application’s API key please go to the [Cloud Platform Console](https://console.cloud.google.com/) and create a new project and give it a name you prefer.


## 2. Enable Google Cloud Translation API
With the new project selected, go to `API & Services > Credentials`.
At the Credentials page search for the *Google Cloud Translation API* and enable it.


## 3. Create API Key
Go to `API & Services > Credentials` again and click the button `Create credentials` inside the credentials card.


## 4. Use API Key

Copy your API Key, go back to Sketch and select `Plugins > Translate > Set Google API Key...` in the menu. After that you get prompted to paste your key.
  

## 5. Keep track of your usage
After one year of free usage, you will be charged by Google per translated character. [Here is how you can avoid this.](https://github.com/symdesign/sketch-auto-translate/wiki/Use-without-API-Key)