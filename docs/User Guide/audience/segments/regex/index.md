# [![Braze Learning course](https://www.braze.com/docs/assets/img/bl_icon3.png?5f6465f63e399dec15d7020b6f4d2452)](https://learning.braze.com/regular-expression-basics-for-braze){: style="float:right;width:120px;border:0;" class="noimgborder"} Regular expressions

> Regular expression, known commonly as a regex, is a sequence of characters that defines a search pattern. Regular expressions let you validate text groupings and perform find and replace actions. Braze uses regular expressions to give you a more flexible string matching solution in your segmentation and campaign filtering for your target audience.<br><br>This page covers string filter operators, regular expressions (regex), how to use them, frequently asked questions, and a regex debugger to test regular expressions.

<!--<iframe width="560" height="315" src="https://www.youtube.com/embed/" title="Video" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen class="media_embed "></iframe>

-->

The linked Braze Learning course shows how regular expressions can be used and tested on [Regex101](https://regex101.com/). This page also includes an [in-house regex tester](#regex-debugger), a helpful reference page, sample data referenced in the regex Braze Learning video, and frequently asked questions.

## Resources

- [Regular expression basics](https://learning.braze.com/regular-expression-basics-for-braze) Braze Learning course
- [Regex Cheat Sheet](https://www.braze.com/docs/regex_cheat_sheet)
- [Sample Data RTF](https://www.braze.com/docs/assets/download_file/regex-dummy-data.rtf?a2fce36c12fb35f03ae3b0819aca3ee8)
- [Custom attribute data types](https://www.braze.com/docs/user_guide/data/activation/custom_data/data_types#strings) (full string and array operator tables)

## String filter operators {#string-filter-operators}

Use these operators when filtering string custom attributes (and similar string fields) in the segment builder. Braze uses [Perl Compatible Regular Expressions (PCRE)](https://www.pcre.org/current/doc/html/pcre2syntax.html) for regex filters. For the complete data-type tables, see [Strings](https://www.braze.com/docs/user_guide/data/activation/custom_data/data_types#strings) and [Arrays](https://www.braze.com/docs/user_guide/data/activation/custom_data/data_types#arrays).

### Choose an operator

| Operator | Match type | Case sensitivity | Multi-value limit | Example |
| -------- | ---------- | ---------------- | ----------------- | ------- |
| **Is any of** | Exact match against any listed value | Case sensitive | Up to 256 values | Values `gold`, `Gold` only match a profile whose attribute is exactly `gold` or exactly `Gold`—not `gold_tier`. |
| **Is none of** | Exact match against none of the listed values | Case sensitive | Up to 256 values | Values `gold`, `silver` exclude profiles whose attribute is exactly `gold` or `silver`. |
| **Contains any of** | Partial (substring) match against any listed value | Case sensitive | Up to 256 values | Value `gold` matches `gold`, `gold_tier`, and `former_gold_tier`. |
| **Doesn't contain any of** | No listed value appears as a substring | Case sensitive | Up to 256 values | Value `gold` matches profiles that do not include `gold` anywhere in the string. |
| **Matches regex** | Partial match or regular expression | Not case sensitive for segment filters (equivalent to `/gi`) | Pattern up to 10,000 bytes | Pattern `gold` matches `gold`, `Gold`, and `gold_tier`. Pattern `^gold$` matches only the exact value `gold` (any casing). |
| **Does not match regex** | Does not partially match the string or regex | Not case sensitive for segment filters | Pattern up to 10,000 bytes | Blank values are not included—see the [FAQ](#frequently-asked-questions). |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 .reset-td-br-4 .reset-td-br-5 aria-label="String filter operators" }

### Case sensitivity

| Context | Case sensitivity | Example |
| ------- | ---------------- | ------- |
| Custom attribute names | Case sensitive | `Home_City` and `home_city` are different attributes. |
| Exact and contains operators (**is any of**, **is none of**, **contains any of**, **doesn't contain any of**) | Case sensitive | Filter value `gold` matches `gold` but not `Gold`. |
| Segment **matches regex** or **does not match regex** | Not case sensitive (equivalent to `/gi`) | Pattern `gold` matches `gold`, `Gold`, and `GOLD`. |
| Custom event trigger properties and trigger filters | Case sensitive unless you add `(?i)`. See [Regex debugger](#regex-debugger). | Pattern `STOP` matches `STOP` but not `stop`. Pattern `(?i)STOP(?-i)` matches both. |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Case sensitivity" }

### Match many values at once

To match more than one value in a single filter, use a multi-value operator or a regex pattern with OR logic:

- **Is any of** or **contains any of:** Enter each value as its own entry in the filter (up to 256). Do not rely on commas or pipes inside a single field to create OR logic for these operators.
- **Matches regex:** Use alternation (`|`) for OR logic in one pattern. Anchor with `^` and `$` when you need exact values and want to avoid partial matches:

```
(^gold$)|(^silver$)|(^bronze$)
```

For very large value lists (thousands of IDs, emails, or zip codes), use a [CSV import](https://www.braze.com/docs/user_guide/audience/manage_audience/import_users/csv_import) over a long **is any of** or regex list. Large multi-value or regex filters can hit audience complexity or per-filter size limits—see [Target audience is too complex to launch](https://www.braze.com/docs/user_guide/audience/segments/troubleshooting#target-audience-is-too-complex-to-launch) and [Filter exceeds 10,000 bytes](https://www.braze.com/docs/user_guide/audience/segments/troubleshooting#filter-exceeds-10000-bytes-or-is-too-long-to-save).

### Regex anchors, wildcards, and escaping

These tokens control where a pattern matches and how special characters are treated:

| Token | Meaning | Example |
| ----- | ------- | ------- |
| `^` | Start of the string | `^San` matches values that begin with `San` |
| `$` | End of the string | `@braze.com$` matches values that end with `@braze.com` |
| `.` | Any single character | `a.c` matches `abc` and `a-c` |
| `\w` | Word character | `^San \w` matches `San Francisco` |
| `\d` | Digit | `^1?718\d{7}` matches many `718` phone formats |
| `\` | Escape a special character | `\.` matches a period `.`; `\+` matches a plus sign `+` |
| Pipe character | Alternation (OR) | `gmail|yahoo` matches either substring |
{: .reset-td-br-1 .reset-td-br-2 .reset-td-br-3 aria-label="Common regex tokens" }

For a longer token list, see the [Regex cheat sheet](https://www.braze.com/docs/regex_cheat_sheet).

### How array **includes value** differs from regex

On array custom attributes:

- **Includes value** and **includes any of** require an exact match to an array element (case sensitive).
- **Matches regex** can partially match an array element, or match a regular expression (pattern up to 10,000 bytes).

On string custom attributes, there is no **includes value** operator—use **is any of** for exact matches, **contains any of** for substrings, or **matches regex** for patterns.

## Regex debugger

**Important:**


This tool is only meant as a reference, and does not guarantee that the regex matches 100% with the Braze platform. Regular expressions in Braze for segmentation and filters automatically add the `/gi` modifier. The [gi modifier](https://w3schools.sinsixx.com/jsref/jsref_regexp_modifier_gi.asp.htm) is used to do a case-insensitive search of all occurrences of a regular expression in a string.

Regular expressions for custom event trigger properties and trigger filters use the `/g` modifier (case sensitive, see [g modifier](https://www.w3schools.com/jsref/jsref_regexp_g.asp)) and do not use the `/i` modifier. For case insensitivity for custom event trigger properties and trigger filters, use `(?i)` instead. For example, `Matches regex (?i)STOP(?-i)` catches any use of "STOP" in any case (such as "stop", "please stop", and "never stop sending me messages").





<div>
This form allows for basic validation and testing of regular expressions.
​
Regex:
​
<div class="input-group">
  <div class="input-group-prepend"><span class="input-group-text">/</span>
  </div>
 <input id="regex_input" value="" class="form-control" placeholder="regex" style="" />
 <div class="input-group-append"><span class="input-group-text">/gi</span>
 </div>
</div>
<br />
Check Value(s): <textarea style="" placeholder="match string" id="regex_text"></textarea><br /><br />
​
Matched Results<span id="reg_count"></span>: <div id="regex_results"></div>
</div>
<style type="text/css">
#regex_text {
  -moz-appearance: textfield-multiline;
  -webkit-appearance: textarea;
  border: 1px solid #ced4da !important;
  overflow: auto;
  padding: 2px;
  resize: both;
  white-space: pre-wrap;
  width:100%;
  height: 250px;
  padding: 5px 15px 5px 1.2em;
  border-radius: 0.25rem;
}
#regex_input {
  border: 1px solid #ced4da !important;
  padding: 0 15px 0 5px;
}
#regex_input.invalid {
  background-color: #f8eef7;
}
.regex_highlight {
  background-color: #66d4b333;
}
#regex_results {
  width: 100%;
  min-height: 2em;
  padding: 5px 15px 5px 0.2em;
}
</style>
<script type="text/javascript">
$( document ).ready(function() {
  function update_inputmatch() {
    var regexInput = $('#regex_input').val();
    var validreg = true;
    $('#regex_input').removeClass('invalid');
    try {
      var regex = new RegExp(regexInput,'gi');
      $('#regex_results').html('');
    } catch(e) {
      $('#regex_input').addClass('invalid');
      validreg = false;
      $('#regex_results').html('Invalid Regular Expression').prepend('&nbsp;&nbsp;&nbsp;');
    }
    if (validreg){
      if ($('#regex_text').val() ) {
        if (regexInput) {
          var input_str = $('#regex_text').val().split(/\r?\n/);
          var input_replaced = [];
          var reg_count = 0;
          for (var i = 0; i < input_str.length; i++) {
            var inp_rep = ''
            var matched = input_str[i].match(regex);
            if (matched) {
              inp_rep = '<i class="far fa-check-square"></i> ';
              reg_count++;
            }
            else {
              inp_rep = '<i class="far fa-square"></i> ';
            }
            inp_rep += input_str[i].replace(regex,'<span class="regex_highlight">$&</span>');
            input_replaced.push(inp_rep)
          }
          if (reg_count) {
            $('#reg_count').html(' (' + reg_count + ')');
          }
          else {
            $('#reg_count').html('');
          }
          $('#regex_results').html(input_replaced.join('<br />'));
        }
      }
      else {
        $('#regex_results').html('');
      }
    }
  }
  $('#regex_input, #regex_text').keyup(function(k){
    update_inputmatch();
  });
});
</script>




## Frequently asked questions

### Are string filter values case-sensitive?

It depends on the operator:

- **Is any of**, **is none of**, **contains any of**, and **doesn't contain any of** are case-sensitive.
- **Matches regex** and **does not match regex** in segment filters are not case-sensitive (equivalent to `/gi`).
- Custom attribute names are always case-sensitive.

For a full comparison, see [String filter operators](#string-filter-operators).

### What are the limits for `is any of` and regex filters?

- Multi-value operators such as **is any of** and **contains any of** accept up to 256 values.
- A regex pattern can't exceed 10,000 bytes (the same limit as any individual segment filter value). Very large lists can make an audience too complex to launch—use a [CSV import](https://www.braze.com/docs/user_guide/audience/manage_audience/import_users/csv_import) instead. See [Troubleshooting](https://www.braze.com/docs/user_guide/audience/segments/troubleshooting#errors).

### Does the `does not match regex` filter include blank values?

No. If the value is blank, the user will not be included in the `does not match regex` filter.

### How do I match any of several exact values (OR logic) for a string custom attribute?

Use **is any of** when you have a manageable list of exact values (up to 256). To express the same logic with regex, use alternation with start and end anchors so each value matches exactly and you do not pick up partial matches. For example, to match `gold`, `silver`, or `bronze` exactly:

```
(^gold$)|(^silver$)|(^bronze$)
```

See also [Match many values at once](#match-many-values-at-once).

### How do I filter for inbox-specific email addresses when segmenting?


Use the email address filter, set it to `matches regex`. Then reference the regex for email addresses:

```
[a-zA-Z0-9.+_-]+@[a-zA-Z0-9.-]+\.[a-zA-Z.-]+
```

We can break this regex down to the following three parts:

- `[a-zA-Z0-9.+_-]+` is the beginning of the email address before the at `@` character. So the "name" in "name@example.com".
- `[a-zA-Z0-9.-]+` is the first part of the domain. So the "example" in "name@example.com".
- `[a-zA-Z.-]+` is the last part of the domain. So the "com" in "name@example.com".



### How do I filter for email addresses associated to a specific domain?

Say you want to filter for emails ending with "@braze.com". You would use the email address filter, set it to `matches regex`, and enter "@braze.com" in the regex field. The same applies for any other email domain.

![Filter for an email address that matches regex of "@braze.com".](https://www.braze.com/docs/assets/img/regex/regeximg1.png?cccd568c92cf223cf96d6da344095bae)

### How can I use filter number strings for values ≥ x or ≤ x?

If you're searching for values greater than or equal to (≥) x, use the following regex:

```
^([x-y]|\d{z,})$
```

Where `x-y` is the range of numbers (0-9) of the first digit, and `z` is the one more the number of digits of x. For example, for values greater than or equal to 50, the regex would then be `^([5-9][0-9]|\d{3,})$`.

If you're searching for values less than or equal to (≤) x, use the following regex:

```
^([x-y]|[a-b])$
```

Where `x-y` is the range of numbers (0-9) of the first digit, and `a-b` is the lower bound range of x. For example, for values less than or equal to 50, the regex would then be `^([5-9][0-9]|[0-4][0-9])$`.

### How do I filter custom attributes that start with a specific string?

Use the caret symbol (`^`) to denote what the string starts with, then enter the name of the custom attribute you want to specify.

For example, if you're trying to target users who live in cities that start with "San", your regex would be `^San \w`. With this regex, you would successfully target users from cities like San Francisco, San Diego, San Jose, and so on.

![Filter for a city that matches regex of "^San \w".](https://www.braze.com/docs/assets/img/regex/regeximg2.png?528e4a1b3e06acaade0766e40a77772c)

### How do I filter for specific phone numbers?

Before using regex to filter phone numbers, remember that numbers logged for user profiles must be in [E.164](https://en.wikipedia.org/wiki/E.164) format, as specified in [User phone numbers](https://www.braze.com/docs/user_guide/channels/sms_mms_and_rcs/message_setup/user_phone_numbers).

Assuming you're searching for US phone numbers, use the regex format `1?\d\d\d\d\d\d\d\d\d\d`, where each repetition of `\d` is a digit you want to specify. The first three digits are the area code.

Likewise, the format for UK phone numbers is `^\+4\d\d\d\d\d\d\d\d\d\d\d`. Any other country would be the respective country code, followed by the necessary number of `\d` repetitions for each remaining digit. So in the case of Lithuania with a country code of "3", their regex would be `^\+3\d\d\d\d\d\d\d\d\d\d`.

If your UK mobile numbers are stored without a leading `+` in the common format starting with `447` (for example, `447123456789`), you can match them with:

```
^447\d{9}$
```

For example, let's say you wanted to filter users by phone number for a specific area code, "718". Use the phone number filter, set it to `matches regex`, and enter the following regex:

```
^1?718\d\d\d\d\d\d\d
```

![Filter for a phone number that matches regex of "^1?718\d\d\d\d\d\d\d".](https://www.braze.com/docs/assets/img/regex/regeximg3.png?3c8dc03bb925b636825428a7b35c705b)

### How does regex matching differ between segments and custom event trigger properties?

Segment filters automatically apply case-insensitive matching (equivalent to the `/gi` modifier). Custom event trigger properties and trigger filters use case-sensitive matching (equivalent to `/g` only).

If you need case-insensitive matching on a trigger property, use inline flags in your pattern—for example, `(?i)STOP(?-i)` to match `stop`, `STOP`, or `Stop`.

For more examples, see the note in the [Regex debugger](#regex-debugger) section.

