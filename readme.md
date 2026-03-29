# Домашнє завдання до Теми 2. Проектування баз даних з використанням семантичних моделей

#### Результат виконаного ДЗ

![Results](./nf1.jpg)

![Results](./nf2.jpg)

# Код для створення табличок в НФ3:

```
CREATE TABLE `homework_schema`.`customers` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `address` VARCHAR(255) NULL,
  PRIMARY KEY (`id`));

CREATE TABLE `homework_schema`.`orders` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `client_id` INT NOT NULL,
  `order_date` DATE NOT NULL DEFAULT (CURRENT_DATE()),
  PRIMARY KEY (`id`),
  CONSTRAINT `rel_customer`
    FOREIGN KEY (`client_id`)
    REFERENCES `homework_schema`.`customers` (`id`));

CREATE TABLE `homework_schema`.`order_items` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `order_id` INT NOT NULL,
  `item` VARCHAR(45) NOT NULL,
  `quantity` INT NOT NULL DEFAULT 1,
  PRIMARY KEY (`id`),
  CONSTRAINT `rel_order_id`
    FOREIGN KEY (`order_id`)
    REFERENCES `homework_schema`.`orders` (`id`));


```

![Results](./schema.jpg)