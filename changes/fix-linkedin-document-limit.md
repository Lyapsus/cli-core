### Fixed

- **A large LinkedIn table is cut to what a document takes, not refused whole.** `envelopeOfLinkedin` cut a table with
  no record type of its own to 1 MiB of JSON, but a document's text takes at most 1,000,000 characters, so a plain
  ASCII table between the two (a long login history) was refused whole instead of kept up to that length. It is now
  cut at the last line under both limits, and the import still says the rest is not searchable.
