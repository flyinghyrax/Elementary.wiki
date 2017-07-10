Elementary supports several languages already, and can be simply translated into other languages.

## Supported languages

Elementary currently includes the following translations:

| Language | Code |
|----------|------|
| English | `en` |
| French | `fr` |
| German | `de` |
| Dutch | `nl` |
| Russian | `ru` | 
| Vietnamese | `vi` |
| Brazilian Portuguese | `pt-BR` |

You can view the translation files for the included languages in the "\Elementary\\@Resources\Languages\" folder.

## Setting the language

1. Open the file "\Elementary\\@Resources\shared.inc" in a plain-text editor, such as Notepad, Notepad++, or Sublime Text.
2. Find the "language" variable under the "[Variables]" section.
3. Set the part after the "=" sign to the code for the language in the table above
4. Save the file
5. Refresh any loaded Elementary skins

## Creating a new translation

(todo)

### Translation file naming

The name of your new translation file is important because of the way the "language" variable is used in the weather skin.

It is used in two ways:

1. It matches the name of a file in the "\Elementary\@Resources\Languages\" folder
2. It is inserted into the URL when retrieving data from weather.com, in order to get weather conditions translated to the correct language.

Therefore, in order for translations in the weather skin to work correctly, the file name for your translation should be a valid locale code supported by the weather.com. I use the two letter [IS0 639-1 code][iso639-1] for the language followed by an optional [ISO 3166-1][iso3166-1] two letter region identifier if the translation is region-specific (for example, "pt-BR" for Brazilian Portuguese).

Together, the language code and region code separated by a hyphen form a valid [RFC 4656][rfc4656] language tag which functions as a locale code when requesting data from weather.com. You can search for and verify language and region tags using [this tool][subtag-tool]. _Weather.com does not support all valid locales, but I have not been able to locate documentation which lists the locales which weather.com definitely supports._ For now, the only way to verify if a locale code will return a correct translation from weather.com is to check manually. You can substitute your code into the following URL and inspect the response in your browser:

h<i></i>ttp://wxdata.weather.com/wxdata/weather/local/JAXX0047?unit=m&dayf=3&locale=**[CODE HERE]**&cc=*

For example:
http://wxdata.weather.com/wxdata/weather/local/JAXX0047?unit=m&dayf=3&locale=en-GB&cc=*

[iso639-1]: <https://en.wikipedia.org/wiki/ISO_639-1>
[iso639-1-list]: <https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes>
[iso3166-1]: <https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2>
[rfc4656]: <https://www.w3.org/International/articles/language-tags/>
[subtag-tool]: <https://r12a.github.io/app-subtags/>

## Contributing translations

(todo)
