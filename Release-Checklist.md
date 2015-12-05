You've merged a PR or pushed something to `master`.
Now you want to release those changes as a new version of ppl.
This is how you get that done.

#### Step 1: Wait for the Travis CI build

The Travis build tests the gem against multiple Ruby versions.
It's the last line of defense against accidentally breaking things in subtle ways.
Wait until it's green before moving forwards with the release.
It's here to help.

#### Step 2: Figure out the new version number for your release

ppl uses [semantic versioning](http://semver.org/).

#### Step 3: Prepare the release commit

The version number from step 2 needs adding to [`lib/ppl.rb`](https://github.com/ppladdressbook/ppl/blob/master/lib/ppl.rb) and [`ppl.gemspec`](https://github.com/ppladdressbook/ppl/blob/master/ppl.gemspec).
The value of `spec.date` in the gemspec also needs to be updated to the current date.
Then just commit all that with a brief commit message mentioning the version number.

#### Step 4: Prepare the release tag

```bash
$ git tag -a 2.3.3
```

#### Step 5: Push to GitHub

```bash
$ git push origin master --tags
```

#### Step 6: Update the changelog

Create a [new post](https://github.com/ppladdressbook/ppladdressbook.github.io/new/master/_posts) on ppladdressbook.org.
The easiest way to do this is to write good release notes in step 4 and copy them here.
Use the first line of the tag message for the summary, and put the rest in the body.
Use this as a template, replacing all the bracketed bits as you go.

```
---
title: [version number]
summary: [top line of your tag message here]
date: [today's date]
layout: changelog
section: development
categories: [changelog]
permalink: /development/changelog/[version number]
---

[tag message body here]
```

#### Step 7: Build the gem

```bash
$ gem build ppl.gemspec
```

#### Step 8: Push the gem

```bash
$ gem push ppl-2.3.3.gem
```