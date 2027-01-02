# Changelog

## v0.1.0
- `GET /api/v1/me`: the current reader.

## v0.2.0
- `GET /api/v1/isbn/{isbn}`: what the public sources know about an ISBN; nothing is stored.

## v0.3.0
- `GET /api/v1/isbn/{isbn}` takes the ISBN-13 as thirteen digits; schemas `Isbn`, `IsbnAuthor`, `IsbnSeries`; problems carry no `detail`, validation errors carry `{field, code}`; a problem body marks an answer from Libris itself. Supersedes v0.2.0, which nothing pins.

## v0.4.0
- `Isbn` no longer carries `sources`: the answer says what is known, not who knew it.

## v0.5.0
- `Isbn` becomes `IsbnLookup` and carries `kind` (`BOOK`, `BD`, `MANGA`); `IsbnAuthor` and `IsbnSeries` become `Author` and `Series`; `ValidationProblem` folds into `Problem`, whose `errors` is optional. No byte of an answer changes but the new field.

## v0.6.0
- `POST /api/v1/bookshelves/{id}/books`: a copy of the book on the bookshelf, the body a `NewBook`, the book as the reader submits it, with or without an ISBN; `IsbnLookup` carries `copies`, the copies on the reader's bookshelves; `CurrentReader` carries `defaultBookshelf`; schemas `Copy` and `Bookshelf`; the body examples live under `components/examples`.

## v0.6.1
- `POST /api/v1/bookshelves/{id}/books`: `id` is typed as a string with a uuid pattern instead of `format: uuid`, until Contracteer 4.1.0. No byte of a request or an answer changes.

## v0.6.2
- `NewBook.title`, `Author.name` and `Series.name` refuse a blank value with a `pattern` beside their `minLength: 1`. No byte of a request or an answer changes.

## v0.7.0
- `GET /api/v1/books`: the reader's catalogue, the house's books with a copy on a bookshelf they belong to, fifty at a time as a shelf reads; `after` the id of the last book received; the answer a `BookPage`, `books` and `next`, the `after` of the next page, null on the last, verified on its shape, no example; schema `Edition`, the thirteen fields of a published version of a work, `isbn13` nullable, the blank title refused; `NewBook`, `IsbnLookup` and `Book` compose over it with `allOf`, `IsbnLookup` its `isbn13` never null and `copies`, `Book` the stored edition addressed by `id` with `copies`; these three no longer say `additionalProperties: false`. No byte of an existing answer changes.

## v0.8.0
- `GET /api/v1/covers/{name}`: a stored cover by the name of its picture, the hash of its bytes, an `image/*` body, JPEG or WebP as stored, `Cache-Control: public, max-age=31536000, immutable`; `404` when no cover bears the name. `Edition` loses `coverUrl`; `CoverCandidate` `{source, url}`, `source` the name Libris knows the source by; `IsbnLookup` gains `id`, the house's edition when it holds the ISBN, null when it does not, and `covers`, the candidates in the order to try them, the house's own alone when it holds the edition, and keeps `coverUrl` deprecated as the first candidate's url or null; `NewBook` gains `coverSource`, nullable, the name of the source of the cover the reader chose; `Book` gains `coverUrl`, the relative address of the stored cover or null. `ONE_PIECE_1` answers three candidates, `ONE_PIECE_2_OWNED` the house's own. `coverUrl` on the lookup now names the first candidate's picture, inventaire.io's where it was Open Library's; every other byte of an existing answer stays. The `201` of the add and every error response lose their example bodies, verified on their schema; `ADD_ONE_PIECE_1` leaves with them, the `201` case generated.

## v0.8.1
- `POST /api/v1/bookshelves/{id}/books`: the `201` is keyed again, `201_ADD_ONE_PIECE_1` on the bookshelf id and on the body `NewOnePiece1`, so the case sends an ISBN whose check digit holds; its answer stays verified on its schema, with no example. No byte of a request or an answer changes.

## v0.8.2
- `GET /api/v1/covers/{name}`: `400` when the text is not a cover name, sixty-four lower-case hexadecimal digits, keyed `400_NOT_A_COVER_NAME` on the path example `ABC`, verified on the `Problem` schema with no example; `404` stays for a well-formed name no stored cover bears. A malformed name answered `404` before.

## v0.9.0
- The document moves to OpenAPI 3.1.0: `nullable` leaves, a field that may be null says `type: [<type>, "null"]`, `Edition.series` is a `Series` or null by `oneOf`, `CurrentReader.defaultBookshelf` and `Copy.bookshelf` point at `Bookshelf` directly, and the cover's `200` body is `image/*` with no schema. `Book.coverUrl` gains a `pattern`, the address of the cover operation; `CoverCandidate.url` is a `uri-reference`; the bookshelf `id` of `POST /api/v1/bookshelves/{id}/books` is a `format: uuid` again, so a text that is not one answers `400` or `404` with a `Problem`. The cover's `200` no longer names JPEG or WebP: any image, under the media type it was stored with. `404_UNKNOWN_ISBN` sends `9782000000013`, which no source knows, where `9782000000006` had become a real record; `ONE_PIECE_1` offers inventaire.io at `100x600`. No byte of an answer changes.

## v0.10.0
- `IsbnLookup` loses `coverUrl`, deprecated since v0.8.0: `covers` says it all. Nothing else changes.

## v0.11.0
- Bookshelves and their members. `GET /api/v1/bookshelves`: the bookshelves the reader belongs to, each a `ReaderBookshelf`, a `Bookshelf` with the reader's `role` on it, `MembershipRole` `OWNER` or `VIEWER`. `POST /api/v1/bookshelves`: a `NewBookshelf` `{name}`, the reader its one owner, `201` the `Bookshelf`, `400` a blank name, `409` a name taken. `GET /api/v1/bookshelves/{id}`: a `BookshelfWithMembers`, its `members` each a `Member`, a `Reader` `{id, displayName}` with their `role`; `404` when the reader is not a member. `GET /api/v1/readers`: every `Reader` Libris knows. `POST /api/v1/bookshelves/{id}/members`: a `NewMember` `{readerId, role}`, `201` the `Member`, `400` a reader Libris does not know, `404` a bookshelf the reader does not own, `409` a reader already a member. `PUT /api/v1/me/default-bookshelf`: `{id}`, `204`, `404` a bookshelf the reader does not own.
- No schema says `additionalProperties: false` any more: an answer may carry a field the document does not name, and the verifier no longer refuses it. The `400` of `POST /api/v1/bookshelves/{id}/books` reads *The request is invalid*, as the new operations' do. No byte of an existing request or answer changes.

## v0.12.0
- `GET /api/v1/series`: the series of the reader's catalogue, each with an edition on a bookshelf they belong to, by name, in one answer, an array of `Series` `{name, volumeCount, coverUrl, kind}`, `volumeCount` the editions on the reader's bookshelves, `coverUrl` the first edition's as a shelf reads or null, `kind` the one every edition shares or null; verified on its shape, no example. The edition's `Series` becomes `SeriesEntry`, its place in a series; the kind becomes a schema of its own, `Kind`, which `Edition.kind` and `Series.kind` share. No byte of an existing answer changes.

## v0.12.1
- `GET /api/v1/series` promises no order: the screen sorts the series. No byte of an answer changes. Supersedes v0.12.0, which nothing pins.

## v0.13.0
- `GET /api/v1/series/{id}`: a series of the reader's catalogue with its editions, a `SeriesWithBooks`, the `Series` with `books`, at least one `Book`, the editions of the series on a bookshelf the reader belongs to, each with its copies there, in no promised order, not paged; verified on its shape, no example; `400` an id that is not one; `404` when no edition of the series sits on a bookshelf the reader belongs to, keyed `404_NOT_IN_MY_CATALOGUE`. `Series` gains `id`, required, the series' own. No byte of an existing answer changes but the new field.

## v0.14.0
- `GET /api/v1/books/{id}`: an edition of the reader's catalogue, the catalogue's `Book` read for one edition, with its copies on the bookshelves the reader belongs to, at least one; verified on its shape, no example; `400` an id that is not one; `404` when no copy of the edition sits on a bookshelf the reader belongs to, keyed `404_NOT_IN_MY_CATALOGUE`. No schema changes; no byte of an existing answer changes.

## v0.15.0
- `GET /api/v1/series-names`: the names of the series the house holds, an array of strings, each once, none blank, in no promised order; verified on its shape, no example. No schema changes; no byte of an existing answer changes.

## v0.16.0
- `DELETE /api/v1/copies/{id}`: a copy removed from a bookshelf the reader owns, its edition kept, `204` with no body; `400` an id that is not one; `404` when the reader owns no such copy, an id Libris does not know, a copy already removed, or one on a bookshelf they join as a guest or do not belong to; keyed `204_REMOVE_ONE_PIECE_1` and `404_NOT_MY_COPY`. `Copy.bookshelf` becomes a `ReaderBookshelf`, the reader's `role` on the copy's bookshelf, wherever a copy appears: `Book`, `IsbnLookup` and the add's `201`; `ONE_PIECE_2_OWNED` answers its copies with a role. No byte of an existing answer changes but the new field.

## v0.17.0
- `GET /api/v1/author-names`: the names of the authors the house holds, an array of strings, each once, none blank, in no promised order; verified on its shape, no example. No schema changes; no byte of an existing answer changes.

## v0.18.0
- `PUT /api/v1/books/{id}`: an edition the house holds, saved with the fields the reader sends, any reader, whether or not a copy sits on their bookshelves; the body an `EditionDetails`, the fields of `Edition` but `isbn13`, with no `coverSource`; `200` the `Book` as saved, with its copies on the reader's bookshelves, maybe none, verified on its shape; `400` the body refused or an id that is not one; `404` when no edition has the id; keyed `200_EDIT_ONE_PIECE_2` on `ONE_PIECE_2_OWNED`'s id and the body `EditOnePiece2`, and `404_UNKNOWN_BOOK`. `Edition` splits: `EditionDetails` holds its fields but `isbn13`, and `Edition` composes over it with `allOf`, adding `isbn13`. `POST /api/v1/bookshelves/{id}/books` now writes the fields sent over an edition the house holds, `coverSource` still ignored then; `GET /api/v1/series-names` and `GET /api/v1/author-names` answer the names some edition carries. No byte of an existing answer changes.

## v0.19.0
- `GET /api/v1/books` gains `q`, optional, the words of a search: the books of the reader's catalogue the words find, or the nearest when they find none, in the order of the catalogue, fifty at a time, `after` as before; absent, empty or blank, the catalogue as before; no new problem, any text is a query. `BookPage` gains `near`, required: true when its books are the nearest to words that find none, false otherwise, on an empty page and with no `q`. No byte of an existing answer changes but the new field.

## v0.20.0
- `PUT /api/v1/me/readings/{bookId}`: the reader's reading of an edition of their catalogue, saved whole, the body a `Reading`, `state` a `ReadingState` (`TO_READ`, `READING`, `FINISHED`, `ABANDONED`) or null and `rating` an integer from 1 to 5 or null; `200` the `Reading` as saved; `204` when the body holds neither, the reading forgotten; `400` the body refused or an id that is not one; `404` when no copy of the edition sits on a bookshelf the reader belongs to; keyed `200_SET_READING`, `204_FORGET_READING`, `400_RATING_OUT_OF_RANGE` and `404_NOT_IN_MY_CATALOGUE`. `GET /api/v1/me/readings`: the books of the reader's catalogue whose reading of theirs has the `state` asked, `TO_READ` or `READING`, required, an array of `Book`, verified on its shape, no example; `400` a state absent or not one of the two. `GET /api/v1/books/{id}` answers a `BookWithReadings`, a `Book` with `myReading`, the reader's `Reading` or null, and `readings`, an array of `HouseholdReading`, a `Reading` with its `reader`. No byte of an existing answer changes but the two new fields.

## v0.21.0
- `PUT /api/v1/me/tags/{bookId}`: the reader's tags on an edition of their catalogue, saved whole, the body an array of at most 10 `TagName`; names that match ignoring case and accents count as one; `200` an array of `Tag`, the household's tags on the edition, each name once, in no promised order, whatever the body, an empty array included; `400` the body refused or an id that is not one; `404` when no copy of the edition sits on a bookshelf the reader belongs to; keyed `400_TAG_NAME_TOO_LONG` and `404_NOT_IN_MY_CATALOGUE`, the `200` case generated. `GET /api/v1/tag-names`: the names of the tags the reader can see, theirs and those on the editions of their catalogue, each once, in no promised order. `GET /api/v1/books` gains `tag`, optional, a `TagName` matched ignoring case and accents: the books of the reader's catalogue that carry it, whatever reader put it, in the order and the pages of the catalogue; with `q`, the words search among them, `near` as for any search; `400` a text that is not a tag's name, keyed `400_TAG_TOO_LONG`. `GET /api/v1/books/{id}` answers a `BookDetails`, the `BookWithReadings` renamed, with `tags`, required, an array of `Tag`. Schemas `Tag`, `name` and `mine`, true when the reader is among those who put it, and `TagName`, 1 to 30 characters, the first and the last not a space. `Problem.type` is described as naming the problem, read after the status. No byte of an existing answer changes but the new field.

## v0.22.0
- `GET /api/v1/me/latest-books`: the books of the reader's catalogue whose copies were added last, no parameter; `200` an array of `Book`, ten at most, the one whose latest copy on a bookshelf the reader belongs to was added last first, verified on its shape, no example. No byte of an existing answer changes.

## v0.23.0
- `GET /api/v1/isbn/{isbn}`: `IsbnLookup` gains `myReading`, `readings` and `tags`, required, named and shaped as on `BookDetails`: the reader's reading, the other readers' and the household's tags of the edition when `copies` lists a copy, null and two empty arrays when it lists none; the examples `ONE_PIECE_2_OWNED` and `ONE_PIECE_1` carry them. `POST /api/v1/bookshelves/{id}/books`: `201` an `AddedCopy` in place of a `Copy`, a `Copy` with `bookId`, required, the id of the edition stored, and `myReading`, `readings` and `tags`, required, as on `BookDetails`; the `201` case still generated. `Copy` unchanged where it is listed. No byte of an existing answer changes but the new fields.

## v1.0.0
- One vocabulary, every rename at once. Paths: `/api/v1/books` and `/api/v1/books/{id}` become `/api/v1/editions` and `/api/v1/editions/{id}`; `/api/v1/me/latest-books` becomes `/api/v1/me/latest-editions`; `/api/v1/me/readings/{bookId}` and `/api/v1/me/tags/{bookId}` take `{editionId}`; `POST /api/v1/bookshelves/{id}/books` becomes `POST /api/v1/bookshelves/{id}/copies`. Properties: `books` becomes `editions` on `CataloguePage` and `SeriesWithEditions`; `bookId` becomes `editionId` on `AddedCopy`; `authors` becomes `contributions` on `EditionDetails`; `volumeCount` becomes `editionCount` on `Series`. Schemas: `Edition` becomes `EditionPreview`, `Book` becomes `Edition`, `NewBook` becomes `NewEdition`, `BookDetails` becomes `AnnotatedEdition`, `BookPage` becomes `CataloguePage`, `SeriesWithBooks` becomes `SeriesWithEditions`, `Author` becomes `Contribution`, `HouseholdReading` becomes `ReaderReading`; new `ReadersView`, the `myReading`, `readings` and `tags` that `AnnotatedEdition`, `IsbnLookup` and `AddedCopy` each carried; the role of a reader and the role of a contribution are the schemas `ReaderRole` and `ContributionRole`. The descriptions say edition where they said book, and no longer name the household. Breaking: no old name is kept, both sides move together; but the names, no byte of an answer changes.

## v1.1.0
- The photo scan. `GET /api/v1/me`: `CurrentReader` gains `photoScanEnabled`, a required boolean, true when this Libris can read photos. `POST /api/v1/photo-scans`: request `multipart/form-data`, one to four parts `photos`, each an `image/jpeg` of 3 MB at most; `200` a `PhotoScan`, a schema of its own with the members of `IsbnLookup`, every edition field nullable but `contributions`: with an `id`, the edition Libris holds under the ISBN read, as the lookup answers it (example `HELD`); with a null `id`, what the photos say, with inventaire.io's cover on offer when it has one (example `SCANNED`); `400` the validation problem (example `400_FIVE_PHOTOS`), `404` on a Libris that cannot read photos, `503` the photo scan unavailable. No byte of an existing answer changes but the new field.

## v1.2.0
- The wish list. `ReadersView` gains `myWish`, the reader's `Wish` or null, and `wishes`, the `ReaderWish` of the other readers who belong to a bookshelf the reader belongs to, both required, answered with or without a copy: `IsbnLookup`, `PhotoScan`, `AnnotatedEdition` and `AddedCopy` carry them; a `Wish` is its `wishedAt`, a date-time, a `ReaderWish` a `Wish` with its `reader`. `PUT /api/v1/me/wishes/{editionId}`: the reader wishes a held edition, `200` the `Wish`, made now or kept from before, `404` when Libris holds no such edition (examples `200_WISH_ONE_PIECE_2`, `404_NO_SUCH_EDITION`). `DELETE /api/v1/me/wishes/{editionId}`: `204`, with or without a wish there. `POST /api/v1/me/wishes`: the body a `NewEdition`, the edition created or written as the add does, with no copy; `201` a `WishedEdition`, the `editionId` and the readers' view; `400` the validation problem. `GET /api/v1/wishes`: `200` a `Wishes`, `readers`, the other readers who share a bookshelf with the reader, and `editions`, each a `WishedBy`, an `Edition` with everyone's `wishes` for it, the latest first. `POST /api/v1/bookshelves/{id}/editions/{editionId}/copies`: a copy of a held edition with nothing of it sent, `201` an `AddedCopy`, `404` for a bookshelf the reader does not own or an edition Libris does not hold. `GET /api/v1/editions/{id}` answers `200` also for an edition the reader or a reader who shares with them wishes, `copies` then empty. An add ends the reader's wish for the edition. No byte of an existing answer changes but the two new fields.

## v1.3.0
- The bookshelf filter. `GET /api/v1/editions` and `GET /api/v1/series` take `bookshelf`, an optional query parameter, the id of a bookshelf the reader belongs to: the editions with a copy on it, each with its copies on every bookshelf of the reader, narrowing together with `q`, `tag` and `after`; the series with an edition on it, their `editionCount`, `coverUrl` and `kind` read over their editions on that bookshelf. An id that names no bookshelf, or one the reader does not belong to, is answered `200` with nothing, an empty page and no series, the two never told apart (example `200_NOT_MY_BOOKSHELF`); `400` for one that is not an id, which `GET /api/v1/series` did not answer before. No byte of an answer changes without the parameter.

## v1.4.0
- The series by kind. A series has a name and a kind: `Series.kind` is always a `Kind`, never null, and a name the reader's catalogue holds under two kinds is answered by two series, by `GET /api/v1/series` and each at its own `GET /api/v1/series/{id}`. `Series`, and `SeriesWithEditions` with it, gains `sharesName`, a required boolean, true when the reader's catalogue holds a series of this name under another kind, the same with or without `bookshelf`. `GET /api/v1/series-name-kinds`: `200` an array of `SeriesNameKinds`, the `name` of each series some held edition carries, once, with its `kinds`, one at least, in no promised order; `GET /api/v1/series-names` stays as it is. No byte of an existing answer changes but the new field and a `kind` that is no longer null.
