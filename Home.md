During various life processes such as studying, planning, working, and even resting, we gather a lot of information of information of varying severity and type, that need to be stored somewhere. Usually this important function is being performed by our overloaded minds. Sometimes we use notebooks, but usually it is very hard to find needed information among of myriads of notes.

**_«Oh my mind»_** is a project of web-service, which tries to solve problem with forgetting and organizing all small and not so small pieces of information which you would like to remember - notes, lists, photos, audio's and video clips. It designed to store and organize information in smart way by flexible tagging system and "divide and rule"  approach.

So, briefly, we have:

1. `Minder` - a independent, preferably indivisible unit of information. It can be text, markdown, html, list, photos, videos or audios, etc. Each type of minder is supposed to have own model, derived from abstract `Minder` model.

2. `Tag` - label that determines the subject of `minders`. `Tag` have level from `0` to `10`. `Tag` with `0` level are top-level tag, and `tags` of other levels are complementary, they just clarifies the main, top-level `Tag`. For example, `Rails` and `NodeJs` are top-level tags, as they determine a domain of knowledge. `api` and `recipes` are tags with level `1`. 

`Minder` that hasn't any tag, automatically is being assigned to the special tag `Inbox`. When any other tag assigned to the `Minder`, `Inbox` tag is removed from `Minder`.

3. `Index` - a collection (list) of minders, selected by given tags. So, If we add some minders with above tags, we can have next automatically built index (let's call it 'Development`):

4. `Workspace` - the «box» for collection of `minders`, `tags` and `indexes`. 

* `Rails`
  * `api`
    * Rails API Minder 1
    * Rails API Minder 2
    * ...
* `NodeJs`
  * `api`
    * NodeJs API Minder 1
    * NodeJs API Minder 2
    * ...
  * `recipes`
    * NodeJs recipe 1
    * ...

Index only is built for not empty combination of tags (which have minders). For example, we haven't minders under `Rails` `recipes`, so we don't include this tag to the index. 

There are 3 types of built-in, «native», automatically generated indexes:
1. `Global` `Index` - index of all `minders`.
2. `Index` for each top-level `Tag`.
2. `Inbox` `Index` - index of untagged `minders`.


![](http://i.piccy.info/i9/09339ef5f4b931a22f90c5b6357c3893/1564002540/50538/1329505/Oh_my_mind.png)