I love segmenting everything, thought I invested something, but realised its already called Quadratic Probing.

Efficient Scalable hashing.

```ts
type Segment<T> = {
    startIndex: number,
    array: T[]
}

let segments: Segment<string>[] = [] // in rust we can use BTreeMap, as it support ranged queries

const SEGMENT_SIZE = 10

function findSegment(index) {
    let segment = null
    for (let i = segments.length - 1; i >= 0; i--) {
        const { startIndex } = segments[i]
        if (startIndex > index) {
            continue
        } else if (startIndex + SEGMENT_SIZE <= index) {
            continue
        } else {
            return i
        }
    }
    return -1
}

function sortSegments() {
    segments.sort((a, b) => a.startIndex - b.startIndex)
}

function addItem(item) {
    const index = parseInt(item)
    let segmentIndex = findSegment(index)
    console.log(segmentIndex)
    if (segmentIndex < 0) {
        segments.push({
            startIndex: parseInt(`${index / SEGMENT_SIZE}`) * SEGMENT_SIZE,
            array: []
        })
        sortSegments()
    }
    segmentIndex = findSegment(index)
    console.log(segmentIndex)
    segments[segmentIndex].array[index - segments[segmentIndex].startIndex] = item
}

addItem(1)
addItem(0)
addItem(5)
addItem(8)
addItem(10)
addItem(10023)
console.log(segments)
```