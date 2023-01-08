Idea is to store unbound data in storage. Do do so a specific space of page is designated to storage page index of the next page, and the remaining space of page can be used for the payload from unbound-data.

# Strategies for storing page index

So as we pages have a fixed size, with first few bytes reserved for storing 'Page payload size'.

Now for Linked page list, in every page we need to store the page-index, so we need to reserve some portion of page-payload space to do so.

Question is where do we store it within the page-payload. What's faster for both read & write.

## 1) Storing page index of next page in 1st few bytes

Pros:

1. Faster read operation & list traversal. (Traversal can be done by reader first few bytes of the page-payload)
2. Faster write if next page index is known.

Cons:

## 2) Storing page index of next page in last few bytes of page payload

Pros:

Cons:

How to update next-page index faster? As we pay have to overwrite next page-index.

Just store that page-payload in RAM. (Only the last page of the list)