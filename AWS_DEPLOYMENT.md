# Week 7 AWS Elastic Beanstalk Deployment Evidence

- **Student Name:** Manjula Joshi
- **Student ID:** 77576093
- **AWS Region:** Asia Pacific (Sydney), `ap-southeast-2`
- **Elastic Beanstalk URL:** `http://ccd-week7-calculator-env.eba-itejwrk2.ap-southeast-2.elasticbeanstalk.com`
- **Platform:** Corretto 21 on 64-bit Amazon Linux 2023, single `t3.micro` instance
- **Artifact:** `calculator-webservice/target/calculator-webservice-1.0.0.jar`
- **Health Endpoint Tested (`/`):** HTTP 200 with `{"service":"ccd-week7-calculator","status":"ok"}`. The AWS console showed health `Ok`.
- **Info Endpoint Tested (`/api/info`):** HTTP 200 with `{"student":"Manjula Joshi","service":"calculator-webservice"}`.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. Manjula Joshi confirmed that `Ccd-week7-calculator-env` was terminated and the `ccd-week7-calculator` application was deleted in AWS.

## Reflection & Observations

1. `server.port=${PORT:5000}` lets Spring Boot listen on the port supplied by the environment and defaults to 5000, the port used by the Elastic Beanstalk Java SE reverse proxy in this deployment.
2. With inputs 10 and 5, `CalculatorClient` received HTTP 200 for all four operations. Add returned 15.0, subtract 5.0, multiply 50.0, and divide 2.0. A separate live divide-by-zero request returned HTTP 400 with `{"error":"Cannot divide by zero"}`.
3. SOAP typically wraps each request and response in an XML envelope, which adds markup. WSDL describes operations and schemas and can be used to generate typed clients. The calculator's REST endpoints use standard HTTP requests and compact JSON that can be read with curl, Postman, or Java's built-in HTTP client.
4. Maven packaging succeeded on Java 21 with all five tests passing. The public DNS record was available before the Mac's resolver refreshed, so the live checks used the published address for that hostname.
5. Terminating the environment releases its managed compute resources and stops those resources from consuming additional instance hours or credits. AWS charges for the underlying resources according to the account's pricing and Free Tier eligibility. [AWS Elastic Beanstalk pricing](https://aws.amazon.com/elasticbeanstalk/pricing/)
