# devops 3

Практическое задание по занятию "Введение в Terraform"

# Задание 1

![Ответ на задание 1](https://github.com/Francotirado/devops-3/blob/main/img/1.jpg)

Согласно указанному .gitignore допустимо хранить личную или секретную информацию в файле personal.auto.tfvars

![Ответ на задание 2](https://github.com/Francotirado/devops-3/blob/main/img/2.jpg)

`random_string = nT9zEaGDXBkPo4zG`

В первой секции не указан второй параметр блока ресурсов:

```
│ Error: Missing name for resource
│ 
│   on main.tf line 24, in resource "docker_image":
│   24: resource "docker_image" {
│ 
│ All resource blocks must have 2 labels (type, name).
```

Во второй секции намеренно сделаны ошибки в названиях параметров

```
│ Error: Invalid resource name
│ 
│   on main.tf line 29, in resource "docker_container" "1nginx":
│   29: resource "docker_container" "1nginx" {
│ 
│ A name must start with a letter or underscore and may contain only letters, digits, underscores, and
│ dashes.

│ Error: Reference to undeclared resource
│ 
│   on main.tf line 31, in resource "docker_container" "nginx":
│   31:   name  = "example_${random_password.random_string_FAKE.resulT}"
│ 
│ A managed resource "random_password" "random_string_FAKE" has not been declared in the root module.
```

![Ответ на задание 3](https://github.com/Francotirado/devops-3/blob/main/img/3.jpg)

![Ответ на задание 4](https://github.com/Francotirado/devops-3/blob/main/img/4.jpg)

Опасность использования ключа `-auto-approve` заключается в том, что новая версия кода применится автоматически без валидации, что может привести к потере данных

Пригодиться этот ключ может в случае, если мы уверены в том, что необходимо применить изменения. Это позволит автоматически принять все изменения без ручных подтверждений

![Ответ на задание 5](https://github.com/Francotirado/devops-3/blob/main/img/5.jpg)

![Ответ на задание 6](https://github.com/Francotirado/devops-3/blob/main/img/6.jpg)

![Ответ на задание 7](https://github.com/Francotirado/devops-3/blob/main/img/7.jpg)

![Ответ на задание 8](https://github.com/Francotirado/devops-3/blob/main/img/8.jpg)

Образ был сохранен из-за включенного в блок `docker_image` параметр `keep_locally = true`

Строчка из документации:

>keep_locally (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.
