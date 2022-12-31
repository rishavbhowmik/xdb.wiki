
Send payload to thread video channel, return response via channel. Use Arc for locking the index ptr, if multiple thread ares required for a single index

```rs
fn poc() {
    use std::sync::{Arc, Mutex};
    use std::thread;
    use std::sync::mpsc::{channel, Sender, Receiver};

    let mut btree_index_lock = Arc::new(Mutex::new(index::UniqueBTreeIndex::from_bytes(&[]).unwrap()));

    let (tx, rx) = channel();

    let (in_tx, in_rx): (Sender<(Vec<u8>, Vec<u8>)>, Receiver<(Vec<u8>, Vec<u8>)>) = channel();

    // new thread to insert
    let (btree_index_lock_clone, tx) = (Arc::clone(&btree_index_lock), tx.clone());
    let t1 = thread::spawn(move || {
        let mut i = 0;
        loop {
            if let Ok(input) = in_rx.recv() {
                let mut btree_index = btree_index_lock_clone.lock().unwrap();
                let result = btree_index.set(input.0.to_vec(), input.1, false);
                tx.send(result.unwrap()).unwrap();
                println!("inserted: items in index {}", btree_index.index_clone().len());
                i += 1;
            }
            if i > 3 {
                break;
            }
        }
    });

    // send input to thread
    in_tx.send((b"1".to_vec(), b"One".to_vec())).unwrap();
    in_tx.send((b"2".to_vec(), b"Two".to_vec())).unwrap();
    in_tx.send((b"3".to_vec(), b"Three".to_vec())).unwrap();
    in_tx.send((b"4".to_vec(), b"Four".to_vec())).unwrap();

    
    // join thread
    t1.join().unwrap();
}
```

# Multi threaded BTree

[Learn more about A Lock-Free B+tree](https://drive.google.com/file/d/16cmwGQqv71ueOY7cwdyRWQG7OBcs57zm/view?usp=share_link)