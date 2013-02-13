MindMup data format for mind maps is JSON, with each idea identified by a numeric ID and, in case of subideas, an ordering rank. 


```
{
id: _idea id_, /* numeric */
title: _idea title_, /* string */
style: { }, /* key-value map of style properties, optional */
ideas: { _rank_: {_sub idea_}, _rank2_: {_sub idea 2_} ... }, /* key-value map of subideas, optional */ 
}
```

ranks are floats, and identify the order of sub-ideas for visualisations. first-level children can be positive or negative. in mapjs visualisation of a mindmap, positive subideas will be painted on the right, top-down in ascending order, negative subideas will be painted on the left, bottom-up in ascending order (so order is always ascending clockwise).

the order of fields isn't important or guaranteed. fields names are case sensitive.