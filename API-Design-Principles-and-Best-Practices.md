> [!IMPORTANT]
> This page will hold our API design principles, style guide, and best practices, once they're complete. For now, see the doc [Design: API Engineering and Design Principles](https://docs.google.com/document/d/1aKQ55fRdCxvYd9XMd2p9PJxQuSuEIPJoE9-O-pSjWsQ/edit#heading=h.bknox3ib8wpb)

> [!NOTE]
> The key words _MUST_, _MUST NOT_, _REQUIRED_, _SHALL_, _SHALL NOT_, _SHOULD_, _SHOULD NOT_, _RECOMMENDED_,  _MAY_, and _OPTIONAL_ in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## API Guiding Principles



### Do not break backwards compatibility
Changes to the API itself _MUST NOT_ break API consumers. This covers both changes to the API itself, and changes CiviForm admins make to programs or questions.

Some examples of what this means:
- Once a field is in the API, we _MUST NOT_ remove it because someone might be depending on it.
- We _MUST NOT_ change the meaning, formatting, or semantics of existing fields.
- Even if a question is removed from a program, we still _MUST_ return it in the API, because consuming code might be expecting it.
- If breaking changes must be introduced, the API version _MUST_ be incremented. See [API Versioning](#api-versioning) for more.

#### Further Reading
- [AIP-180: Backwards compatibility](https://google.aip.dev/180)

### Plan for future flexibility
This is the corollary to "Do not break backwards compatibility".

Because we can't remove or update fields after they've been added, we _SHOULD_ keep future flexibility in mind. Additionally, even if it's not an explicit promise of the API, API consumers may come to depend on it. (See [Hyrum's Law](https://www.hyrumslaw.com/#:~:text=Not%20all%20consumers%20depend%20upon,it%20will%20violate%20consumer%20expectations.))

For example:
- Instead of including an `author` field on a book object that holds the author's name, we might structure it as a child object, like
    ```json
    {
      "title": "A Civic Technologist's Practice Guide",
      "isbn": "978-1735286501",
      "author": {
        "name": "Cyd Harrell",
      }
    }
    ```  
  This allows us to add additional author information in the future without adding too many top-level fields to the `book` object. Use this strategy when it's reasonably likely that this object could grow in the future.
- Name properties specifically, to allow adding other related fields. Instead of `author`, name the field `author_name` so you can later add `author_birthday`. Use this as an alternative to a full child object, when it's likely you'll only want to include a couple fields about an entity in the parent object.
- Leave room for options to be added in the future. For example, by using enums instead of booleans. See [Use enums instead of booleans](#use-enums-instead-of-booleans) below.

### The CSV is (primarily) for people, JSON is for machines
The semantics of the JSON API and the CSV _SHOULD_ be the same.

The JSON API is primarily designed for machine consumption, while the CSV export is optimized for human readability. This will result in some differences between how information is presented, but the semantics of the data should be the same.

For example, if the JSON API exposes a `submitter_type` concept that can be `APPLICANT` or `TRUSTED_INTERMEDIARY`, the CSV _SHOULD_ use the same semantics. We _SHOULD NOT_ expose it as an `is_TI` column that's either `true` or `false`, because this is semantically different from the enum exposed in the JSON API.

The CSV's  prioritization of human readability _MAY_ allow for backwards-incompatible changes, but they _MUST_ be approached with caution and with the full support of the governance committee.

Note that some civic entities use the CSV as part of a process that involves uploading it into their CRM or analytics tools, so a backwards-incompatible change could still cause problems.

### Use Google AIPs and JSON:API as a reference
For design and style questions not answered here, designs _SHOULD_ fall back to the [Google API Improvement Proposals](https://google.aip.dev/) and [JSON:API](https://jsonapi.org/).

AIPs assume Protocol Buffers as the wire format, so not every requirement will apply perfectly, but they are _RECOMMENDED_ as the starting point.

Maintainers _SHOULD_ update this document with additional best practices and design principles, especially when making a design decision that isn't covered in this document (such as query params), or one that contravenes the Google AIPs or JSON:API.

Additionally, APIs _MAY_ respect the precedent set by existing functionality when it conflicts with the guidance from this document or the AIPs.

#### Further Reading
- [AIP-200: Precedent](https://google.aip.dev/200)