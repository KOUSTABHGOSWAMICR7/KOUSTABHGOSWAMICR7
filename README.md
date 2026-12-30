<p>
<picture>
<source media="(max-width: 600px)" srcset="assets/intro-phone.svg">
<img src="assets/intro-wide.svg" width="100%" alt="Koustabh Goswami, full stack engineer. Java, Spring Boot, React, Kafka and Kubernetes.">
</picture>
</p>

I build systems that stay correct when things fail: a customer who clicks Pay twice, a service that stops halfway, a webhook that never arrives. I work at Tata Consultancy Services in India, mostly with Java and Spring Boot.

<p><a href="https://www.linkedin.com/in/koustabh-goswami-kg"><img src="assets/button-linkedin.svg" height="40" alt="LinkedIn"></a></p>

## Payment gateway

A Razorpay-style gateway that takes card, UPI and net banking payments. It runs as separate Spring Boot services on Kubernetes, each with its own database.

<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/demo-payment.gif" width="100%" alt="A card payment going through the gateway step by step. When the same payment is sent again, the customer is not charged twice."></a>

<p>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/button-demo.svg" height="40" alt="Watch the 2-minute demo"></a>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/"><img src="assets/button-loadtest.svg" height="40" alt="See the load test"></a>
<a href="https://github.com/KOUSTABHGOSWAMICR7/payment-gateway-distributed-microservices"><img src="assets/button-code.svg" height="40" alt="Read the code"></a>
</p>

**What it handles**

- **No double charges.** Sending the same payment again returns the first one.
- **Safe card details.** Every card number is encrypted with its own key.
- **Payment events survive a crash.** They are saved with the payment, then sent to Kafka.
- **Webhooks merchants can trust.** Each one is signed, and sent again if it fails.

**How a payment moves**

<p>
<picture>
<source media="(max-width: 600px)" srcset="assets/flow-phone.svg">
<img src="assets/flow-wide.svg" width="100%" alt="How a payment moves: merchant, API gateway, payment service, then the vault for the card and Kafka for events, which the operations service turns into webhooks and settlement">
</picture>
</p>

**Load test results**

<p>
<picture>
<source media="(max-width: 600px)" srcset="assets/results-phone.svg">
<img src="assets/results-wide.svg" width="100%" alt="20,000 payments, 0 failed requests, 200 users at once">
</picture>
</p>

<sub>Tested with JMeter on one laptop with a simulated bank. <a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/">Full report</a></sub>

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme"><img src="assets/demo-codemedia.gif" width="100%" alt="CodeMedia in use: posting a picture, liking it and talking in the live chat"></a>
<h3>CodeMedia</h3>
<p>A social network with picture posts, comments, friends and a live chat.</p>
<p><b>Built with:</b> Node.js, Express, MongoDB, Socket.IO</p>
<p><a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme"><b>See how it works</b></a> · <a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform">Browse the code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme"><img src="assets/demo-chatbot.gif" width="100%" alt="The chatbot explains Git, says it does not know the weather, and gives a coding problem"></a>
<h3>AI chatbot</h3>
<p>A neural network that answers programming questions, and says so when it does not know.</p>
<p><b>Built with:</b> Python, PyTorch, Flask</p>
<p><a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme"><b>See how it works</b></a> · <a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot">Browse the code</a></p>
</td>
</tr>
</table>

I also kept the [first version of the payment gateway](https://github.com/KOUSTABHGOSWAMICR7/distributed-payment-gateway-like-razorpay), from before I split it into services.

## Skills

<p>
<picture>
<source media="(max-width: 600px)" srcset="assets/skills-phone.svg">
<img src="assets/skills-wide.svg" width="100%" alt="Backend: Java, Spring Boot, Spring Cloud, Spring Security, REST APIs. Frontend: JavaScript, React, HTML, CSS. Data: PostgreSQL, MySQL, Redis, Apache Kafka. Reliability: SAGA, Outbox, Idempotency, Circuit breakers. Platform: Docker, Kubernetes, AWS, Prometheus, Grafana, Zipkin.">
</picture>
</p>
