# MPMC Lock-Free RingBuffer Specification

## 1. Memory Model & Publication Safety

- Updates to any slot MUST establish a strict happens-before relationship.
- Writing slot value MUST occur before publishing the sequence number.
- Consumers MUST observe sequence before reading slot value.

---

## 2. Pointer Ownership

- RingBuffer does not own the memory stored inside it.
- The caller is responsible for allocation and lifetime.
- Only heap allocated objects are allowed.

---

## 3. Concurrency Model

- Multi Producer
- Multi Consumer
- Lock-Free
- Non Blocking

---

## 4. Capacity

- Capacity MUST always be a power of two.

---

## 5. Memory Layout

- Head and Tail must be separated by cache padding.
- False Sharing must be avoided.

---

## 6. Allocation Policy

- Allocation happens only inside New().
- Push() and Pop() must not allocate memory.

---

## 7. Overflow Policy

Push on Full → ErrFull

Pop on Empty → ErrEmpty

---

## 8. Metrics

Metrics are optional.

Metrics must never affect the hot path.

---

## 9. Len()

Len() is approximate under contention.

It must never be used for synchronization.

---

## 10. Validation

Implementation must pass:

- go test
- go test -race
- Property Testing
- Linearizability Testing