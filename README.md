# CST8915 - Lab 7: Kubernetes Resources and Microservices

## Demo Video

[Algonquin Pet Store - Lab 7 Demo](https://youtu.be/KNKatxRfQqU)

---

## RabbitMQ Configuration Analysis

### 1. Is RabbitMQ a Stateless or Stateful Application?
RabbitMQ is a stateful application because it saves important information, like messages in queues, settings, and user permissions. Since it keeps this data on disk, it cannot just restart freely without keeping track of its old state. This is why, in Kubernetes, RabbitMQ is usually deployed with a StatefulSet it needs stable storage and a fixed network name so its nodes can find each other and work together as a cluster. Even though apps that send or receive messages can be stateless, the RabbitMQ server itself is not. Only in temporary cases, like short test setups, can RabbitMQ be used without saving data, but this is not common in real production environments.

### 2. The Implications of Running RabbitMQ Without Persistent Storage
Running RabbitMQ without persistent storage means that all messages, queues, and exchange settings disappear if the node restarts, crashes, or if Kubernetes recreates the pod. This setup can be faster because RabbitMQ doesn’t have to write anything to disk, but it also brings a high risk of losing data. It can also put more pressure on memory since everything stays in RAM, which may cause the system to crash if the load is too high. In Kubernetes, using temporary storage makes RabbitMQ lose its identity and all its data when a pod is moved or replaced, causing slow and inefficient recovery. This approach is only suitable for non‑critical tasks where losing messages is acceptable. For important systems, especially those involving money or orders, persistence should always be enabled.

### 3. What Happens When the RabbitMQ Pod is Deleted or Restarted?
When a RabbitMQ pod is deleted or restarted, it stops running and then starts again as a fresh instance. If RabbitMQ is not using persistent storage, all messages, queues, and settings stored in memory are lost, and the pod comes back empty, as if it were new. Any apps connected to it will temporarily lose their connection and need to reconnect once the pod is running again. If persistent storage is enabled, RabbitMQ can reload its data when it restarts, but there will still be a short interruption while the pod shuts down and starts back up.

### 4. Potential Solutions
A few practical solutions can prevent problems when a RabbitMQ pod is restarted or deleted. The most important fix is to use persistent storage, so RabbitMQ can keep its messages and settings even after the pod restarts. Deploying RabbitMQ as a StatefulSet in Kubernetes also helps because it gives each pod a stable identity and consistent storage. Another solution is to use quorum queues, which store data across multiple nodes so the system can recover if one node fails. Finally, running multiple RabbitMQ nodes in a cluster improves reliability because if one pod goes down, the others can continue working without losing data.

### 5. Does Azure Service Bus Solve the Issues Identified?
Yes. Using Azure Service Bus solves these issues because it is a "managed service," meaning Microsoft takes over the responsibility of saving your data. In this lab, if the RabbitMQ pod restarts, all messages are lost because they are stored on a temporary disk that disappears. Azure Service Bus, however, automatically stores every message on permanent, high-availability storage that stays safe even if a server fails. By switching to this service, you no longer have to worry about configuring StatefulSets or Persistent Volumes yourself, as the persistence is built-in and managed by the cloud provider.

