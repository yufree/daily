---
title: You probably don’t care about Unix File Mode & octmode bitwise comparison but
  let’s talk about it anyway
date: '2026-11-29'
linkTitle: https://www.r-bloggers.com/2026/11/you-probably-dont-care-about-unix-file-mode-octmode-bitwise-comparison-but-lets-talk-about-it-anyway/
source: R-bloggers
description: |-
  <p>For some reason during the summer holidays I was browsing the R source code and stumbled upon this piece of code in check_permissions.<br />
  ## Phase A. Directories at least 700, files at least 400.<br />
  if (length(allfiles)) {<br /> mode</p>
  <strong>Continue reading</strong>: <a href="https://www.r-bloggers.com/2026/11/you-probably-dont-care-about-unix-file-mode-octmode-bitwise-comparison-but-lets-talk-about-it-anyway/">You probably don’t care about Unix File Mode & octmode bitwise comparison but let’s talk about it ...
disable_comments: true
---
<p>For some reason during the summer holidays I was browsing the R source code and stumbled upon this piece of code in check_permissions.<br />
## Phase A. Directories at least 700, files at least 400.<br />
if (length(allfiles)) {<br /> mode</p>
<strong>Continue reading</strong>: <a href="https://www.r-bloggers.com/2026/11/you-probably-dont-care-about-unix-file-mode-octmode-bitwise-comparison-but-lets-talk-about-it-anyway/">You probably don’t care about Unix File Mode & octmode bitwise comparison but let’s talk about it ...