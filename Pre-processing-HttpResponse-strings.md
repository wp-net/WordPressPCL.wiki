Some times, you need to pre-processing the httpResponse message before Deserialize it.
* Add log
* Transform message content
* ...

In order to do it, you can use the "HttpResponsePreProcessing" function available on the WordPressClient.
This function take the httpResponse content string as parameter, and must return a string that will be Deserialize.

```
// Add a HttpResponsePreProcessing function :
client.HttpResponsePreProcessing = (response) =>
{
    string updatedResponse = response;

    // Do something here on the updatedResponse

    return updatedResponse;
};
```

Example : When you deploy a WordPress website on Microsoft Azure, rest apis add a html code before every request (https://social.msdn.microsoft.com/Forums/azure/en-US/8faac1fa-3d47-4149-aec0-f0a9a09f9744/php-wordpress-rest-api-prepending-html-with-location-header?forum=windowsazurewebsitespreview).

In order to correct it, you can add a HttpResponsePreProcessing function that will deletes the html code before the kson content :

`
client.HttpResponsePreProcessing = (responseString) =>
        {
            var clearedString = responseString.Replace("\n", "");
            var regex = @"\<head(.+)body\>";
            return System.Text.RegularExpressions.Regex.Replace(clearedString, regex, "");
        };
`

Linked PR: #50
