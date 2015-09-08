## state of things as of 2015-07-22 WD

Let's focus on **follow** verb

Activity Streams 2.0 Vocabulary already defines an instance of owl:Class

* as:Follow

Activity Streams 2.0 [pull request #191: Add collection properties and relationship types](https://github.com/jasnell/w3c-socialwg-activitystreams/pull/191). This pull request proposes few new properties related to concept of **following**:

* as:relationships
* as:isFollowing
* as:isFollowedBy

### as:Follow
* http://www.w3.org/TR/2015/WD-activitystreams-vocabulary-20150722/#dfn-follow
* https://github.com/jasnell/w3c-socialwg-activitystreams/blob/22490a1832952faaf99d9cdacd7a0506fe4543f0/activitystreams-vocabulary/activitystreams2.owl#L797

Currently this class doesn't seem to have any other purpose than **filter activity by particular verb**. AS 2.0 doesn't depend on RDF Schema based inference so we don't need it for defining rdfs:domain and rdfs:range of properties.

### as:isFollowing & as:isFollowedBy

While AS 2.0 Vocabulary already defines **as:Follow**, we find need to add two additional properties to express following relationships. One can find [strong discouragement from TimBL to define inverse properties](https://github.com/mnot/I-D/issues/39#issuecomment-89789736). I will present later how defining of verbs as instances of rdf:Property addresses this problem.

### as:relationships

While it provides way to *follow your nose* to collection of all objects with rdf:type including as:Relationship, it doesn't provide way to filter by particular type of relationship. I will present later how defining of verbs as instances of rdf:Property can address this problem.

## proposed alternative

I propose defining verbs as instances of rdf:Property seeing many benefits to such approach.

![direct relation](https://docs.google.com/drawings/d/1xcuJoZDrVmd3zGTIaxlMf1FQVoU0fKxpnzsvTHd3Ojo/pub?w=960&h=720)

### as:follow

Used as value of *as:action* rather than *rdf:type*!

![activity](https://docs.google.com/drawings/d/1Y3JwrP4ohpFUfFRzufzC0GDGdl3RgJwlk9it9D5KUXs/pub?w=960&h=720)

#### filtering by verb

It allows to **filter activity by particular verb** in almost exact the same way. For example in javascript

```js
activity.action.includes('follow')
```
instead of 
```js
activity['@type'].includes('Follow')
```

in addition it provides easy 'dot notation' without [issues related to aliasing in JSON-LD context](https://lists.w3.org/Archives/Public/public-linked-json/2015Sep/0000.html) `"type": "@type"`


#### qualified relations

Defining **follow** verb as rdf:Property doesn't require defining additional properties like **as:isFollowing** and **as:isFollowedBy**. One can just use it as value of **as:relationship** and swap **as:object** and **as:subject** to use it in desired direction!

![relationship](https://docs.google.com/drawings/d/1UT8vXtcsZ20KzrrxZor8NP_FfbQKzuHDaz8AYvv9Rr0/pub?w=960&h=720)
![relationship reverse](https://docs.google.com/drawings/d/1DywlWRat6GN7PjC03H__7Y4SgbObNIs38IWFyS8mZNs/pub?w=960&h=720)


#### collections

Defining **follow** verb as rdf:Property allows reusing it in similar way as in qualified relations. For example in [ldp:DirectContainer](http://www.w3.org/TR/ldp/#ldpdc) as value of either *ldp:hasMemberRelation* or *ldp:isMemberOfRelation*

*NOTE: since Social WG currently explores possibility of ignoring httpRange-14, I choose not to get into distinction between [ldp:DirectContainer](http://www.w3.org/TR/ldp/#ldpdc) and [ldp:IndirectContainer](http://www.w3.org/TR/ldp/#ldpic)!*

![container](https://docs.google.com/drawings/d/1v5FmVAfuxbs_F0IvNH9qRgtxGnqJ1DUKSGmkgrD_sbo/pub?w=960&h=720)

![container reverse](https://docs.google.com/drawings/d/16amASpXCdVsYIL_EAEfOteHKPGCCDQaW7GESbC_zqdE/pub?w=960&h=720)

##### filtering by verb
Also we can use *follow your nose* approach by following *ldp:membershipResource* in reverse direction, instead of need to define new *as:relationships*. Thanks to [JSON-LD embedding](http://www.w3.org/TR/json-ld/#embedding) we can also **filter discover containers by verb** without need to retrieve them.

list of people someone follows
```js
container['ldp:hasMemberRelation'].includes('follow')
```

list of people who follow someone
```js
container['ldp:isMemberOfRelation'].includes('follow')
```

##### activity counters

TODO

* https://github.com/schemaorg/schemaorg/issues/137
** !!! https://github.com/schemaorg/schemaorg/issues/137#issuecomment-56270890 (and Gregg's reply)
* https://github.com/schemaorg/schemaorg/pull/514


### xAPI
xAPI community currently works on modeling verbs as instances of rdf:Property
* http://xapi.vocab.pub/datasets/adl/verbs/

## see also

* [Reification](http://www.w3.org/TR/rdf-schema/#ch_reificationvocab)
* [Defining N-ary Relations on the Semantic Web](http://www.w3.org/TR/swbp-n-aryRelations/)
* Linked Data Paterns
** [Qualified Relation](http://patterns.dataincubator.org/book/qualified-relation.html)
** [N-ary Relation](http://patterns.dataincubator.org/book/nary-relation.html)

### misc

![reification](https://docs.google.com/drawings/d/1FrjE9XW8QUJOrcVHK6_eTsysPFNdBtRsTnjCKbBEEyI/pub?w=960&h=720)
![link](https://docs.google.com/drawings/d/1TAgZjj44wCA0yfkuWx7S4w5AJwPie1walPinm0QhVhk/pub?w=960&h=720)