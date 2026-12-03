### Changed — may break callers

- **One first and last name now joins people, in one source or across sources.** By the owner's ruling (a false
  merge costs less than a missed one), the people scan joins people of one full name: a Telegram contact and a mail
  sender, two CRM contacts, two company mailboxes of one name, and namesakes too. The name is compared with script,
  spelling, word order and short forms set aside (`Аня Рябова`, `Anna Ryabova`, `Alex` for `Александр`). Each join
  is a rule merge recorded as `same-name`, or `same-name-namesakes` when more than two people had the name, and
  `undoMerge` (`people unmerge merge:<to>-<from>`) takes each back exactly. A first name alone, a short form of two
  names (`Саша`, `Женя`), a word without letters, a bot or a sender already known as a program, a company, the
  owner, and a pair the owner rejected or separated stay apart. `MatchScan.merged[].signal` gains `same-name` and
  `same-name-namesakes`: a caller that switches on it meets two new values.
- **The first `sync` or `people scan` after the upgrade joins every same-name pair and every group of namesakes
  already in the store.** `people.merges(<person>)` lists each with its method, one person at a time; no list yet
  shows every name merge in a store.
