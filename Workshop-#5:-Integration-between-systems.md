## About 📝
Workshop #5 is about providing communication between services to implement some business flow. Therefore, you can find here topics such as:
- logging
- traceability
- Java HTTP client and OpenFeign library

### Note 🔭

This workshop is fully practical - therefore, the main goal will be to implement a setup of two services that are communication to each other.


## Source code 🗃

You can find the source code that represents the status of the project after this workshop - TBA

## The goal we want to achieve

![image](https://user-images.githubusercontent.com/44784576/207909984-9f134e4a-e6e0-4179-81ce-8f0aeb9fbe03.png)

## What we have

### Components overview

![shop-system-architecture drawio](https://user-images.githubusercontent.com/44784576/207910223-6e5a6217-2e6a-404e-87a8-412527414235.png)

### `shop-service` overview:

**Exposed HTTP REST API:**
- `GET /baskets/{basketId}` - get basket with given ID
- `POST /baskets` - create a new basket
- `GET /baskets/{basketId}/items` - list items in a basket
- `GET /baskets/{basketId}/items/{basketItemId}` - get item in a given basket
- `POST /baskets/{basketId}/items` - create a new item for given basket

* `GET /items` - get list of shop items
* `GET /items/{itemId}` - get shop item with given ID
* `POST /items` - create a new shop item

- `GET /orders/{orderId}` - get order with given ID
- `POST /orders` - create a new order

**Database model:**

![shop-service-db-model drawio](https://user-images.githubusercontent.com/44784576/207913971-8d23524a-e2bc-45d6-9a0f-4676ea6de82a.png)


### `payment-service` overview:

**Exposed HTTP REST API:**
- `GET /payments/{paymentId}` - get payment with given ID
- `POST /payments` - create a new payment
- `PUT /payments/{paymentId}` - update payment with given ID

**Database model:**

![payment-service-db-model drawio](https://user-images.githubusercontent.com/44784576/207914748-7e262533-d37e-49eb-9b6e-cdf6b4a72c10.png)

