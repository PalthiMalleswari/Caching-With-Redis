# What is Redis?

**Redis (Remote Dictionary Server)** is a high-performance, in-memory key-value data store used for caching, real-time analytics, queues, and fast data access.

Redis supports rich data structures:

- **Strings**
- **Lists**
- **Sets**
- **Sorted Sets**
- **Hashes**
- **Streams**
- **Pub/Sub**
- **Bitmaps**
- **HyperLogLog**
- **Geospatial Indexes**

It is widely used .

---

# Why Redis?

| Feature | Explanation |
|--------|-------------|
| **Ultra-fast** | Handles millions of operations per second |
| **Low latency** | Microsecond-level response times |
| **In-memory** | Much faster than disk-based databases |
| **Rich data structures** | Lists, Sets, Hashes, Streams, etc. |
| **Durable** | Supports persistence (RDB & AOF) |
| **Scalable** | Offers clustering & replication |
| **Widely supported** | Compatible with Python, Java, Go, Rust, Node.js, etc. |

---



# Installing Redis

### **Linux / Ubuntu**

- sudo apt update
- sudo apt install redis-server -y

# Running Redis Server

1. Start Redis: redis-server
2. Test the server:redis-cli ping

Output:
PONG


# 🐍 Python Setup
``` bash
Install Redis Python client:
pip install redis

Create a simple Redis client:
import redis

redis_client = redis.Redis(
    host="localhost",
    port=6379,
    db=0
)
