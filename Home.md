# Spring Notes

**Main Concepts** - Inversion of Control (IOC), Dependency Injection (DI), Event handling, Aspect Oriented Programming (AOP)

## JavaBean
* A JavaBean is just a standard
* All properties private (use getters/setters)
* A public no-argument constructor
* Implements Serializable.

## Spring Bean Factory
This acts as a Factory that creates **beans** and manages their life cycles

An **XmlBeanFactory** object creates beans from spring xml. To do this create a factory and get the bean object by calling the **getBean("bean_id")** method

Bean xml has beans declared in it. Each bean can have a unique id attribute

## Spring Application Context

It is a Spring Bean Factory with additional functionalities like AOP, event handling etc

We can create Spring Application Context from spring xml using **ClassPathXmlApplicationContext** object and get beans from **getBean("bean_id")** method

## Property Initialization inside Spring Xml

Inside the spring xml, while declaring the beans, we can initialize bean properties by using the **property** tags inside bean tag

``` xml
<bean ...>
  <property name="type" value="good"/>
</bean>
```
This will work only if the bean deceleration class has a setter inside it

To use **constructor initialization** in spring xml where the bean class has a constructor
``` xml
<bean ...>
  <constructor-arg index="0" type="java.lang.String" value="abcd"/>
  <constructor-arg index="1" type="java.lang.String" value="defg"/>
</bean>
```
The order of class constructor arguments and the argument types can be given

Thus we have seen that we **injecting properties** into the beans created via Application Context through spring xml