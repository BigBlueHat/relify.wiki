Linking all the `LINK` related links

## HTTP

### TimBL's content circa 1991
* `Link:` header description:
  * https://www.w3.org/MarkUp/1995-archive/Elements/LINK.html
    > Servers may also allow links to be added by those who do not have the right to alter the body of a document.
    * found via https://www.w3.org/Protocols/HTTP/Object_Headers.html#link
  * registry mentioned...but link 404's
* `LINK` method: https://www.w3.org/Protocols/HTTP/Methods/Link.html
    * found via https://www.w3.org/Protocols/HTTP/Methods/Post.html#z6
    * found via https://www.w3.org/Protocols/HTTP/Unresolved.html
* `UNLINK` method: https://www.w3.org/Protocols/HTTP/Methods/Unlink.html

### RFC2068 HTTP/1.1 "beta" circa 1997
* `Link:` header: https://tools.ietf.org/html/rfc2068#section-19.6.2.4
  * Link relationship (`rel=`) value limited to `sgml-name` (see ABNF in that section)
  * Also included `rev=` parameter
  * no link relationship registry mentioned
* `LINK` method: https://tools.ietf.org/html/rfc2068#section-19.6.1.2
* `UNLINK` method: https://tools.ietf.org/html/rfc2068#section-19.6.1.3

### RFC5988 Web Linking circa October 2010
* https://tools.ietf.org/html/rfc5988
* defines the `Link` header as...
  > semantically equivalent to the <LINK> element in HTML, as well as the atom:link feed-level element in Atom [RFC4287](https://tools.ietf.org/html/rfc4287).
* includes `rel` and `rev` parameters
  * values can be...
    >   reg-rel-type   = LOALPHA *( LOALPHA | DIGIT | "." | "-" )
    >   ext-rel-type   = URI
* setups up IANA registry and registration process https://tools.ietf.org/html/rfc5988#section-6
  * initially populated with link relationships from:
    * [W3C.REC-html401-19991224](https://tools.ietf.org/html/rfc5988#ref-W3C.REC-html401-19991224)
    * [RFC5005](https://tools.ietf.org/html/rfc5005) -  Feed Paging and Archiving for Atom
    * [powder-dr](http://www.w3.org/TR/powder-dr/#assoc-linking)
    * [RFC5023](https://tools.ietf.org/html/rfc5023) - AtomPub
    * `pubsubhubbub` (link 404's); now in progress [TR/websub](https://www.w3.org/TR/websub/)
    * [RFC5829](https://tools.ietf.org/html/rfc5829) - Link Relation Types for Simple Version Navigation between Web Resources
    * [RFC4946](https://tools.ietf.org/html/rfc4946) - Atom License Extension
    * [RFC4287](https://tools.ietf.org/html/rfc4287) - The Atom Syndication Format
    * [RFC4685](https://tools.ietf.org/html/rfc4685) - Atom Threading Extensions
* the registry: http://www.iana.org/assignments/relation
  * individual registered link relationships are reference-able via sub-paths: `http://www.iana.org/assignments/relation/self`

## HTML

### W3C content circa 1992

#### HTML Tags definition: Anchors `TYPE` attribute equivalent (at that point) to the future `rel` attribute:
* https://www.w3.org/History/19921103-hypertext/hypertext/WWW/MarkUp/Tags.html#4
> An attribute TYPE may give the relationship described by the hyertext link. The type is expressed by a string for extensibility. Strings for types with particular semantics will be registered by the W3 team. The default relationship if none other is given is void.

#### Future direction content:
* `Link` element: https://www.w3.org/History/19921103-hypertext/hypertext/WWW/MarkUp/Future.html#z41
> useful in conjunction with interesting link types such as related-index, related-glossary, parent, author, print-with, copy-with, etc.
* Link types section: https://www.w3.org/History/19921103-hypertext/hypertext/WWW/MarkUp/Future.html#z41
> We should formalize these, and then people actually could implement them.
  * suggests renaming to anchor's `TYPE` to `RELATIONSHIP`
* Link types registry (sort of): https://www.w3.org/History/19921103-hypertext/hypertext/WWW/DesignIssues/LinkTypes.html
  * mostly describes the possibilities of them rather than tightly defining a limited set of string values

### HTML 1.1 circa June 1993
* `rel` and `rev` for anchors and link elements: https://tools.ietf.org/html/draft-ietf-iiir-html-00
  * ..."comma-separated value list"...
* proposes IANA as the registration authority
```
REGISTRATION AUTHORITY

   The HTTP Registration Authority is responsible for maintaining
   lists of:

      Relationship names for link and anchor elements

   It is proposed that the Internet Assigned Numbers Authority or
   their successors take this role.
```

### HTML+ circa November 8, 1993
* `rel` and `rev` for anchors: https://www.w3.org/MarkUp/HTMLPlus/htmlplus_14.html
* Link element definition including `rel` name change and initial registry: https://www.w3.org/MarkUp/HTMLPlus/htmlplus_54.html
* Dealing with Large Documents: https://www.w3.org/MarkUp/HTMLPlus/htmlplus_55.html

### HTML 2.0 RFC1866 circa 1995
* `link` element definition https://www.w3.org/MarkUp/html-spec/html-spec_5.html#SEC5.2.4
  * header link uses `rel="TOC"` to point back to Table of Contents position for that header
* `anchor` element definition includes `rel`/`rev` https://www.w3.org/MarkUp/html-spec/html-spec_5.html#SEC5.7.3

### HTML 3.0 first draft circa 1995
* `link` element definition including `rel`/`rev` and an initial registry: https://www.w3.org/MarkUp/html3/dochead.html
  * mentions how browser UI is effected by their use
  * includes examples of stylesheet as well as "HTML import"-style use
* `rel` and `rev` for anchors: https://www.w3.org/MarkUp/html3/anchors.html

### HTML 3.2 circa 1997
* `link` element definition: https://www.w3.org/TR/REC-html32.html#link
  * includes preset list
* `link` element DTD level definition comment in https://www.w3.org/TR/REC-html32.html
```dtd
<!--================== The LINK Element ==================================-->

<!ENTITY % Types "CDATA"
        -- See Internet Draft: draft-ietf-html-relrev-00.txt
           LINK has been part of HTML since the early days
           although few browsers as yet take advantage of it.

           Relationship values can be used in principle:

                a) for document specific toolbars/menus when used
                   with the LINK element in the document head:
                b) to link to a separate style sheet
                c) to make a link to a script
                d) by stylesheets to control how collections of
                   html nodes are rendered into printed documents
                e) to make a link to a printable version of this document
                   e.g. a postscript or pdf version
-->

<!ELEMENT LINK - O EMPTY>
<!ATTLIST LINK
        href    %URL    #IMPLIED    -- URL for linked resource --
        rel     %Types  #IMPLIED    -- forward link types --
        rev     %Types  #IMPLIED    -- reverse link types --
        title   CDATA   #IMPLIED    -- advisory title string --
        >
```
* IETF draft mentioned above: https://tools.ietf.org/html/draft-ietf-html-relrev-00
  * includes some `link`/`a` attribute proposals

### HTML4 circa 1999
* "Other link types" https://www.w3.org/TR/html4/struct/links.html#idx-link-2
* Link types: https://www.w3.org/TR/html4/types.html#type-links

### HTML5 circa October 28, 2014
* `rev` removed from `link`/`a`: https://www.w3.org/TR/html5-diff/#obsolete-attributes
  * returns in HTML5.1
* Link types in HTML5: https://www.w3.org/TR/html5/links.html#linkTypes
* introduces the use of the Microformats wiki for extension: https://www.w3.org/TR/html5/links.html#concept-rel-extensions

### RDFa Core 1.1 circa March 17, 2015
>  in (X)HTML there is no clear way to add new @rel values; RDFa sets out to explicitly solve this problem, and does so by allowing IRIs as values. It also introduces the concepts of terms and 'compact URI expressions' — referred to as CURIEs in this document — which allow a full IRI value to be expressed succinctly.
* `rel` https://www.w3.org/TR/rdfa-core/#A-rel
* `rev` https://www.w3.org/TR/rdfa-core/#A-rev
* both use CURIE Datatype https://www.w3.org/TR/rdfa-core/#h-s_datatypes
* a `term` (non-CURIE or IRI) string is resolvable via the [default vocabulary](https://www.w3.org/TR/rdfa-core/#T-default-vocabulary), [local term mappings](https://www.w3.org/TR/rdfa-core/#T-term-mappings), or MUST be ignored
  * [RDFa Core Initial Context](https://www.w3.org/2011/rdfa-context/rdfa-1.1) includes `license` and mentions the IANA registry...and links to the [`license` definition in XHTML](https://www.w3.org/1999/xhtml/vocab#license)
  * [XHTML Vocabulary](https://www.w3.org/1999/xhtml/vocab#XHTMLMetaInformationModule) defines several more

### HTML5.1 circa November 2016
* [Link types in HTML5.1 Recommendation](https://www.w3.org/TR/html51/links.html#sec-link-types)
* brings back `rev` for RDFa compatibility https://www.w3.org/TR/2016/REC-html51-20161101/changes.html#features-added
* sticks with nearly the same static list of types (re:HTML5)
  * drops `prefetch`
* continues to reference Microformats Wiki as registry

### HTML5.2 Editor's Draft circa May 3 2017
* [Link types in HTML5.2 Editors Draft](https://w3c.github.io/html/links.html#sec-link-types)
* sticks with nearly the same static list of types (re:HTML5.1)
  * adds `external`, [`noopener`](https://w3c.github.io/html/links.html#attr-valuedef-link-type-noopener)
  * brings back `prefetch`
* continues to reference Microformats Wiki as registry

# Other Formats

## Hypermedia Application Language (HAL)
* Link relations: https://tools.ietf.org/html/draft-kelly-json-hal-08#section-8.2
  * defines a CURIE look-up system similar to RDFa's
  * references the [CURIE Syntax 1.0 Note at the W3C](https://www.w3.org/TR/2010/NOTE-curie-20101216/)
  * references IANA as default source