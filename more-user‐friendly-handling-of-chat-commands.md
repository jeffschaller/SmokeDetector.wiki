1. Come up with a proposal (all-inclusive?) and post it as an Issue on the CHQ repo: https://github.com/Charcoal-SE/SmokeDetector/issues
2. discuss which to include and exclude
3. create PR with the consensus

Items:
* `report`: make the split more forgiving (https://github.com/Charcoal-SE/SmokeDetector/pull/10755): change ` urls = argsraw[0].split(' ')` to `urls = argsraw[0].split(sep=None)`
* `reject`: `!!/reject 12345 5 false positives, no known hits.`: account for \d+ (19+ characters)
* `reject`: maybe make exceptions for < 19 chars if: matched by: 'superseded by \d+' or (match('author') && match('request'))
* `watch`: allow leading whitespace
* `addblu`: allow a trailing comment (and just throw away the comment); might be better placed in `get_user_from_list_command`