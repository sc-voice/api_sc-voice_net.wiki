The Digital Pali Dictionary (DPD) API provides access to an abridged version of the [Digital Pali Dictionary](https://digitalpalidictionary.github.io/titlepage.html) in order to support [SC-Voice](https://sc-voice.net) and its companion websites.

### REST GET [/scv/dictionary/en/dpd/:paliWord/Aditi/Amy](https://staging.api.sc-voice.net/scv/dictionary/en/dpd/dhamma/Aditi/Amy)
Returns JSON for DPD entry and audio of given Pali word:

```
{
  "customIpaLimit": 10,
  "cached": 1,
  "ipa": "bhagave",
  "paliGuid": "119d43a994adeee5cb2d18af097033a4",
  "paliWord": "bhagavā",
  "ssml": "<phoneme alphabet=\"ipa\" ph=\"bhagave\">bhagavā</phoneme><break time=\"0.001s\"/>",
  "vnameRoot": "Aditi",
  "vnameTrans": "Amy",
  "volume": "dpd",
  "definition": [
    {
      "type": "masc",
      "meaning": "Sublime One; Blessed One; Fortunate One; Auspicious One; epithet of the Buddha",
      "literal": "having good fortune quality",
      "construction": "√bhaj˖a˖vant"
    },
    ...
  ]
}
```

Where

| property | definition |
| :---- | :---- |
| customIpaLimit | Is the number of new custom IPA REST requests remain in the current 8-hour period |
| cached | 1: response obtained from cache; 0: response generated and cached |
| paliWord | Requested Pāli word |
| paliGuid | Audio GUID for paliWord |
| ipa | AWS Polly IPA for Pali word |
| ssml | AWS Polly SSML for Pali word |
| vnameRoot | AWS Polly voice name for Pali. Only "hi-IN" voices can handle IPA for Pāli. (Aditi) |
| vnameTrans | AWS Polly voice name for entry language. Only "en-XX" voices are supported at this time (Amy) |
| volume | server audio cache volume |
| definition | array of DPD definitions for paliWord |

### REST GET [/scv/dictionary/en/dpd-ipa/:paliWord/Aditi/:ipa](https://staging.api.sc-voice.net/scv/dictionary/en/dpd-ipa/dhamma/Aditi/%C9%96h%C9%99m%20m%C9%99)

Returns JSON for DPD entry and audio of given Pali word with custom IPA:

Returns custom IPA audio for given paliWord.

```
{
  "customIpaLimit": 10,
  "cached": 1,
  "ipa": "bhagave",
  "paliGuid": "119d43a994adeee5cb2d18af097033a4",
  "paliWord": "bhagavā",
  "ssml": "<phoneme alphabet=\"ipa\" ph=\"bhagave\">bhagavā</phoneme><break time=\"0.001s\"/>",
  "vnameRoot": "Aditi",
  "vnameTrans": "Amy",
  "volume": "dpd",
  "definition": [
    {
      "type": "masc",
      "meaning": "Sublime One; Blessed One; Fortunate One; Auspicious One; epithet of the Buddha",
      "literal": "having good fortune quality",
      "construction": "√bhaj˖a˖vant"
    },
    ...
  ]
}
```

Where

| property | definition |
| :---- | :---- |
| customIpaLimit | Is the number of new custom IPA REST requests remain in the current 8-hour period |
| cached | 1: response obtained from cache; 0: response generated and cached |
| paliWord | Requested Pāli word |
| paliGuid | Audio GUID for paliWord |
| ipa | AWS Polly IPA for Pali word |
| ssml | AWS Polly SSML for Pali word |
| vnameRoot | AWS Polly voice name for Pali. Only "hi-IN" voices can handle IPA for Pāli. (Aditi) |
| vnameTrans | AWS Polly voice name for entry language. Only "en-XX" voices are supported at this time (Amy) |
| volume | server audio cache volume |
| definition | array of DPD definitions for paliWord |


### REST GET [/scv/audio/dpd/pli/dpd/:vnameRoot/:paliGuid](https://staging.api.sc-voice.net/scv/audio/dpd/pli/dpd/Aditi/9937cb38e7d47725b5c00449d72eb40e)

Returns Pāli audio MP3 where:

| property | definition |
| :---- | :---- |
| paliGuid | Audio GUID for paliWord |
| vnameRoot | AWS Polly voice name for Pali. Only "hi-IN" voices can handle IPA for Pāli. (Aditi) |
