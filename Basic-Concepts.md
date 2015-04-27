# Report

The report is the result of a scan on commits provided by the commit provider. The report contains a header, footer and rows with violation details.

Report building consists of three components:

## Composer

A Composer takes the result of an analysis and transforms it into a a set of report rows.

It is the composer's job to determine what columns the report will have and how their contents are formatted.

### Available Composers

#### Simple

The "simple" composer lists the commit hash, the author, the beginning of a commit message and violation explanation.

```
athena PhpstormProjects/pgca ‹master› » bin/pgca analyze --report-composer=simple
PGCA report, generated on 2015-04-27 20:08:25
+---------+------------+-------------------------+--------------------------------------------------+
| Commit  | Author     | Commit Message          | Explanation                                      |
+---------+------------+-------------------------+--------------------------------------------------+
| 2dda109 | Ando Roots | Add a note to the RE... | The Summary line should be 50 or less characters |
| 342a207 | Ando Roots | Readme additions        | Commit message is really short                   |
+---------+------------+-------------------------+--------------------------------------------------+
```

#### Blame

The "blame" composer groups violations by author and shows the author's name, violation score and overall percentage of violations compared to the total violation score. Use this to point fingers at people who don't care about good commit messages.

```
athena PhpstormProjects/pgca ‹master› » bin/pgca analyze --report-composer=blame 
PGCA report, generated on 2015-04-27 20:09:58
+------------+--------------------+-----+
| Author     | Blame (high = bad) | %   |
+------------+--------------------+-----+
| Ando Roots | 7                  | 100 |
+------------+--------------------+-----+
```

#### Full

The "full" composer outputs all available data on violation rows. This is best used with a non-visual serializer, such as the Json serializer.

```
athena PhpstormProjects/pgca ‹master› » bin/pgca analyze --report-composer=full --report-serializer=json                                                                                                                           1 ↵
{
    "violations": [
        {
            "shortHash": "2dda109",
            "hash": "2dda10984455c06669a01a2779123e2156d60ac6",
            "authorName": "Ando Roots",
            "commitSummary": "Add a note to the README about config file installation",
            "commitMessage": "Add a note to the README about config file installation",
            "ruleMessage": "The Summary line should be 50 or less characters",
            "ruleName": "message.summaryFiftyOrLessChars"
        }
    ],
    "created": "2015-04-27 20:13:23"
}           
```

## Serializer

A Serializer takes the output of a Report Composer and transforms it into a string.

### Available Serializers

#### Json

```json
athena PhpstormProjects/pgca ‹master› » bin/pgca analyze --report-serializer=json   
{
    "violations": [
        {
            "shortHash": "2dda109",
            "authorName": "Ando Roots",
            "truncatedCommitMessage": "Add a note to the RE...",
            "violationMessage": "The Summary line should be 50 or less characters"
        }
    ],
    "created": "2015-04-27 20:16:53"
}   
```
#### Html

This serializer is still a work in progress.

#### Console

The serializer formats the report as a console table.

```
athena PhpstormProjects/pgca ‹master› » bin/pgca analyze --report-serializer=console
PGCA report, generated on 2015-04-27 20:15:55
+---------+------------+-------------------------+--------------------------------------------------+
| Commit  | Author     | Commit Message          | Explanation                                      |
+---------+------------+-------------------------+--------------------------------------------------+
| 2dda109 | Ando Roots | Add a note to the RE... | The Summary line should be 50 or less characters |
+---------+------------+-------------------------+--------------------------------------------------+
```

## Printer

A Printer takes the output of a Serializer and outputs it somewhere, be it a console, a file, a database or an external API endpoint.

### Available printers

#### Console

Prints the output into the console.

#### File

Prints the output into a file in the filesystem.