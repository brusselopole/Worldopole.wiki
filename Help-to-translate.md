You can help to add translations for Worldopole in your language.

All you have to do is:

1. Create a new directory with your language code in `core/json/locales/`
2. Copy the two files `core/json/locales/EN/{translations,pokes}.json` to your new directory
3. Translate all key-value pairs
4. Do tests with your installation
5. Submit a pull request :+1:

_Note: You don't have to translate everything. Partial translations will work as well._

Thank you!

Tip: Search for missing translation string with the following command
```bash
cd core/json/locales; for i in */translations.json; do echo; echo "### Language: ${i%/*}"; missing=$(awk '{print $1}' EN/translations.json $i | sort | uniq -u); echo "### Missing: $(echo "$missing" | wc -l)"; echo "$missing"; done;
```