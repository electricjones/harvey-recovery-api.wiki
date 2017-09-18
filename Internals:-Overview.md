# Internals: Overview
The Recovery API is built on [Laravel 5.3](http://laravel.com) and is a pretty straightforward implementation. There was no hacking of the core, and only a handful of controllers and services.

The basic idea is:
[[https://github.com/chrismichaels84/harvey-recovery-api/blob/master/Recovery Tracker.v3.png|alt=diagram]]

## Taking a Survey
1. The user is driven to a survey that asks specific questions about their recovery status.
2. The Qualtrics survey `POST`s a urlencoded block of JSON to `api/surveys`
3. The `SurveyController::store()` method accepts that request and 
   - Parses the response into an array
   - Grabs the users phone number and creates a unique hash uuid (tenant_id + phone number)
   - Creates the User if needed using the `UserRepository`
   - Creates the Survey from the responses using the `SurveyRepository`
   - Both of these is a pretty straightforward 1 to 1 mapping to mysql. In the case of the survey, the responses are actually stored as a string of JSON test, not a proper normalized db structure. This makes for simple and flexible retrieval, but no ability to query based on survey responses. Qualtrics gives us that ability.
4. An email is sent with a link to the user's dashboard (/users/{hash_id})

## Viewing the Dashboard
1. The user goes to their dashboard (/users/{hash_id})
2. The `DashboardController::show()` method handles the request
3. (TEMPORARILY) The dashboard updates the answers from the google sheet (see below) (see https://github.com/chrismichaels84/harvey-recovery-api/issues/6)
4. The `DashboardController::show()` method attempts to find the user and their most recent survey (returns 404 if none found)
5. The `DashboardService::buildContent()` method uses the `ContentMapLoader` and the `Answers\Builder` to get the personalized answers for those responses.
6. The `ContentMapLoader` loads and decodes the `content.{local}.json` file with the answers to the survey questions and the correct content. (See [Updating Answers and the Content Map](https://github.com/chrismichaels84/harvey-recovery-api/wiki/Internals:-Overview#updating-answers-and-the-content-map))
7. The `Answers\Builder` loops through the given responses, finding and adding the correct content for each given response. See (See [Building Content from Responses](https://github.com/chrismichaels84/harvey-recovery-api/wiki/Internals:-Overview#building-content-from-responses))
8. The `DashboardService::buildContent()` method builds the `$data` for the `dashboard.blade.php` view
9. That view is returned and parsed by Laravel Blade.

## Updating Answers and the Content Map
When run, the `SheetsJsonFeedBuilder::updateJsonFile()` method
1. Reads the JSON feed from the Google API
2. Parses and cleans that feed
3. Transforms that into the Content Map Format (directly below)
4. Saves that content map as a json file to be loaded by the `DashboardService`

### Content Map
The content map follows the following schema:
```json
{
  "<Question (exactly as survey)>": {
    "<Answer (exactly as survey)>": {
      "<section (lower case)>": [
        {
          "type": "html",
          "body": "html of the whatever to add to that section"
        }
      ]
    }
  },
  
  "Do you need shelter": {
    "Yes, I need shelter now.": {
      "do": [
        {
          "type": "html",
          "body": "Find short-term shelter <a href=\"https:\/\/www.houstonshelters.org\">on this map<\/a>"
        }
      ],
      "know": [
        {
          "type": "html",
          "body": "You can find shelter <a href=\"https:\/\/www.houstonshelters.org\">on this map<\/a>"
        },
        {
          "type": "html",
          "body": "FEMA can assist you with temporary shelter."
        }
      ]
    }
  }
}
```

## Building Content from Responses
The `Answers\Builder` is handed the responses (as an array) and a content map (as an array), and
1. Loops through all the responses
2. Explodes any multiple selection responses on `.,`
3. Loops through each individual response to see if it's question and answer match any question/answer pair in the content map
4. If it does, it adds each bit of content under the correct section.
5 Lastly, it loops through the `_all` property on the content map and adds those bits to the proper sections

## Notes about the Content Map and Personalized Responses
1. In Qualtrics, the questions must match *exactly* with what is in the Webservice portion of "Survey Flow"
2. In the Google Sheet, everything must be *identical* including spaces, capitalization, and punctuation
3. In the google sheet, you may use `>0` or any other number to trigger that content if the answer is greater than the number specified
4. Multiple selection answers come from qualtrics as a comma-separated list. This means that (in order to keep regular commas in answers), all multiple selection answers *must* end in a `.`. For consistency, it's best just to end everything with a period.