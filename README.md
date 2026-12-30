<img src="assets/header.svg" width="100%" alt="Koustabh Goswami. I build Java backends that stay correct when things fail. 20,000 payments load tested, 0 failed requests, 200 users at once.">

<p>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/btn-demo.svg" height="40" alt="Watch the 2-minute demo"></a>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/"><img src="assets/btn-loadtest.svg" height="40" alt="See the load test"></a>
<a href="https://github.com/KOUSTABHGOSWAMICR7/payment-gateway-distributed-microservices"><img src="assets/btn-code.svg" height="40" alt="Read the code"></a>
<a href="https://www.linkedin.com/in/koustabh-goswami-kg"><img src="assets/btn-linkedin.svg" height="40" alt="LinkedIn"></a>
</p>

I'm a software engineer at Tata Consultancy Services in Bhubaneswar, India. I work with Java, Spring Boot and microservices.

In my own projects I look at what goes wrong in real systems: a customer who clicks Pay twice, a service that stops halfway, a webhook that never arrives. My main project is a payment gateway that handles all three.

## [Distributed payment gateway](https://github.com/KOUSTABHGOSWAMICR7/payment-gateway-distributed-microservices)

Merchants sign up, get API keys, and take card, UPI and net banking payments. It is modelled on Razorpay and runs on Kubernetes as separate Spring Boot services, each with its own database.

<a href="https://github.com/KOUSTABHGOSWAMICR7/payment-gateway-distributed-microservices"><img src="assets/gateway-flow.svg" width="100%" alt="How a payment moves through the gateway: merchant, API gateway, payment service, vault, then Kafka to the operations service for webhooks and settlement"></a>

- **A retried payment is charged once.** The same idempotency key returns the original payment.
- **Card numbers stay in the vault.** Each one is encrypted with its own key, and other services only see a token.
- **Payment events survive a crash.** They are saved with the payment first, then published to Kafka.
- **Merchants can trust each webhook.** Every delivery is signed with HMAC-SHA256 and retried if it fails.

<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/card-payment.jpg" width="49%" alt="A captured card payment in the merchant console"></a>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/"><img src="assets/load-test.jpg" width="49%" alt="Load test report: 20,000 payments, 200 users at once, 0 failures"></a>

<sub>The load test ran on one laptop with a simulated bank: 200 users, about 75 payments a second. <a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/">Full report</a></sub>

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme"><img src="assets/demo-codemedia.gif" width="100%" alt="CodeMedia in use: posting a picture, liking it and talking in the live chat"></a>
<h3>CodeMedia</h3>
<p>A social network for developers, with picture posts, comments, likes, friends and a live chat.</p>
<p><sub>Node.js, Express, MongoDB, Socket.IO</sub></p>
<p><a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme"><b>See how it works</b></a> &nbsp;|&nbsp; <a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform">Browse the code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme"><img src="assets/demo-chatbot.gif" width="100%" alt="The chatbot explains Git, says it does not know the weather, and gives a coding problem"></a>
<h3>AI chatbot</h3>
<p>A neural network works out what you are asking about, and says so when it does not know.</p>
<p><sub>Python, PyTorch, Flask</sub></p>
<p><a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme"><b>See how it works</b></a> &nbsp;|&nbsp; <a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot">Browse the code</a></p>
</td>
</tr>
</table>

I also kept the [first version of the payment gateway](https://github.com/KOUSTABHGOSWAMICR7/distributed-payment-gateway-like-razorpay), a single application, from before I split it into services.

## What I work with

<img src="assets/stack.svg" width="100%" alt="Java, Spring Boot, Spring Cloud, Spring Security, REST APIs, PostgreSQL, MySQL, Redis, Apache Kafka, SAGA, Outbox, Idempotency, Circuit breakers, Docker, Kubernetes, AWS, Prometheus, Grafana, Zipkin">
