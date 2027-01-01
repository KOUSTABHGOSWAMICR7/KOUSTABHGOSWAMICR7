<p>
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/top-phone-light.svg">
<source media="(max-width: 600px)" srcset="assets/top-phone-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/top-wide-light.svg">
<img src="assets/top-wide-dark.svg" width="100%" alt="Koustabh Goswami, full stack engineer. I build systems that stay correct when things fail.">
</picture>
</p>

<p><a href="https://koustabhgoswamicr7.github.io/koustabh_goswami_portfolio/"><img src="assets/button-portfolio.svg" height="40" alt="See my portfolio"></a>
<a href="https://koustabhgoswamicr7.github.io/koustabh_goswami_portfolio/resume/"><img src="assets/button-resume.svg" height="40" alt="Resume"></a>
<a href="https://www.linkedin.com/in/koustabh-goswami-kg"><img src="assets/button-linkedin.svg" height="40" alt="LinkedIn"></a></p>

## Payzen

A payment gateway for cards, UPI and net banking, modelled on Razorpay. Built with Spring Boot services on Kubernetes.

<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/preview-payment.gif" width="100%" alt="A card payment going through the gateway step by step. When the same payment is sent again, the customer is not charged twice."></a>

<p>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/demo/"><img src="assets/button-demo.svg" height="40" alt="Watch the demo"></a>
<a href="https://koustabhgoswamicr7.github.io/payment-gateway-loadtest/load-test/"><img src="assets/button-loadtest.svg" height="40" alt="Load test"></a>
<a href="https://github.com/KOUSTABHGOSWAMICR7/payment-gateway-distributed-microservices"><img src="assets/button-code.svg" height="40" alt="Code"></a>
</p>

- **No double charges.** Sending the same payment again returns the first one.
- **Safe card details.** Every card number is encrypted with its own key.
- **Nothing lost in a crash.** Payment events are saved first, then sent to Kafka.
- **Tested under load.** 200 users at once on one laptop, and all 20,000 test payments went through.

<details>
<summary><b>How a payment moves</b></summary>
<br>
<p>
<picture>
<source media="(max-width: 600px)" srcset="assets/flow-phone.svg">
<img src="assets/flow-wide.svg" width="100%" alt="How a payment moves: merchant, API gateway, payment service, then the vault for the card and Kafka for events, which the operations service turns into webhooks and settlement">
</picture>
</p>
</details>

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme"><img src="assets/preview-codemedia.gif" width="100%" alt="CodeMedia in use: posting a picture, liking it and talking in the live chat"></a>
<h3><a href="https://github.com/KOUSTABHGOSWAMICR7/CodeMedia-Social-Media-Platform#readme">CodeMedia</a></h3>
<p>A social network with picture posts, comments, friends and a live chat.</p>
<p>Node.js, Express, MongoDB, Socket.IO</p>
</td>
<td width="50%" valign="top">
<a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme"><img src="assets/preview-chatbot.gif" width="100%" alt="The chatbot explains Git, says it does not know the weather, and gives a coding problem"></a>
<h3><a href="https://github.com/KOUSTABHGOSWAMICR7/Projects_2025_AI_Chat_Bot#readme">AI chatbot</a></h3>
<p>Answers programming questions, and says so when it does not know.</p>
<p>Python, PyTorch, Flask</p>
</td>
</tr>
</table>

## Skills

<p>
<picture>
<source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/stack-phone-light.svg">
<source media="(max-width: 600px)" srcset="assets/stack-phone-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/stack-wide-light.svg">
<img src="assets/stack-wide-dark.svg" width="100%" alt="Backend: Java, Spring Boot, Spring Cloud, Spring Security, REST APIs. Frontend: JavaScript, React, HTML, CSS. Data: PostgreSQL, MySQL, Redis, Apache Kafka. Reliability: SAGA, Outbox, Idempotency, Circuit breakers. Platform: Docker, Kubernetes, AWS, Prometheus, Grafana, Zipkin.">
</picture>
</p>
