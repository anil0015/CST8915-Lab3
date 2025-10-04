# Lab 3 – Full-stack Cloud-native Development (CST8915)

## Demo Video

### video demo: [YouTube Link](https://youtu.be/Ad1y-4sq-Xo)

## Reflection Questions

### Q1: What challenges did you encounter when configuring environment variables in the GitHub Actions workflow?**  
The difficult aspect was figuring out that a front-end project like Vue.js can't just read '.env' files after they're deployed. The values must be set during the construction process. I needed to alter the GitHub Actions process so that the API URLs were put right into the code; otherwise, the storefront wouldn't know where to connect.Even setting up product service was difficult even though i followed the exact instructions but ended up finishing the set up eventually just by making a another repo. 

### Q2: How does deploying microservices on Azure Web App Service differ from running them locally?
Both were OK. Locally, I utilized localhost with a.env file, whereas on Azure, I just specified the environment variables and deployed using the portal. The processes seemed extremely identical, but on separate platforms.

### Q3: Why is it important to use environment variables for configurations in a cloud environment?
Environment variables isolate parameters like URLs and passwords from the code. This is significant since those values vary between environments and you do not want them hardcoded. It also improves security and manageability when deploying across various services.  

---
## Links to Service Repositories

- **Order Service:** [https://github.com/anil0015/order-service-lab2]
- **Product Service:** [https://github.com/anil0015/productservice-python] 
- **Store Front:** [https://github.com/anil0015/store-front]
