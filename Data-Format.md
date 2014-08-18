MindMup data format for mind maps is JSON, with each idea identified by a numeric ID and, in case of subideas, an ordering rank. Format version 2 is active since 3 April 2013.

## version 2
```
{
formatVersion:2, /*numeric, compulsory for root idea, optional for subideas */
id: _idea id_, /* numeric */
title: _idea title_, /* string */
attr : {  /* key-value map of idea attributes, optional */
   style: { }, /* key-value map of style properties, optional */
   collapsed: true/false /* optional */
   attachment: { contentType: _content type_, content: _content_ }
}
ideas: { _rank_: {_sub idea_}, _rank2_: {_sub idea 2_} ... }, /* key-value map of subideas, optional */ 
}
```

Key changes from version 1: 
* style is replaced with attr.style, so background is idea.attr.style.background
* collapsed was moved from style into a top level attribute (idea.attr.collapsed)
* attachments are supported in attr.attachment
* formatVersion attribute is added (only for the aggregate root) and used for automatic content format upgrade 


## version 1
```
{
id: _idea id_, /* numeric */
title: _idea title_, /* string */
style: { }, /* key-value map of style properties, optional */
ideas: { _rank_: {_sub idea_}, _rank2_: {_sub idea 2_} ... }, /* key-value map of subideas, optional */ 
}
```

# general notes

ranks are floats, and identify the order of sub-ideas for visualisations. first-level children can be positive or negative. in mapjs visualisation of a mindmap, positive subideas will be painted on the right, top-down in ascending order, negative subideas will be painted on the left, bottom-up in ascending order (so order is always ascending clockwise).

the order of fields isn't important or guaranteed. fields names are case sensitive.