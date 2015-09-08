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

While it provides way to *follow your nose* to collection of all objects of Type relationship, it doesn't provide way to filter by particular type of relationship. I will present later how defining of verbs as instances of rdf:Property can address this problem.

## proposed alternative

I propose defining verbs as instances of rdf:Property seeing many benefits to such approach.

### as:follow

Used as value of *as:action* rather than *rdf:type*!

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


#### collections

