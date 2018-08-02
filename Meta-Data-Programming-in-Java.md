feign이나 retrofit을 모방하여 만들어 보는 Meta Data Programming.
---
목차
1. Meta Data Programming?
2. Java Annotation
  - 2.1. Java Annotation (built-in)
  - 2.2. Custom Java Annotation (Meta-data-meta-data)
  - 2.3. Java Annotation Case Study
    - Project Lombok
    - Spring Framework
    - AspetJ
    - javax.validation package
    - Jackson Json
3. Reflection - MDP를 하기 위해서는 먼저 Java Reflection 부터. - Runtime
  - 3.1. 클래스 메타 데이터 - Class
  - 3.2. Annotation
  - 3.3. 필드 메타 데이터
  - 3.4. 메서드 메타 데이터
    - Invocation
    - Parameter
  - 3.5. 상속
    - Exception Hierarchy Handling
  - 3.6. Generic

4. 고오급 주제
  - Runtime vs Compile Time 성능
    - Runtime의 성능 최적화: Memory vs Performance
  - Compile Time Annotation Processing
    - APT(Annotation Processing Tool - Java SE7)
    - PAPA(Pluggable Annotation Processing API) 
  - Code Genereation
    - Runtime Code Genereation
  - Proxy
    - CGLIB vs JDK Dynamic Proxy
  - Class와 ClassLoader와 JVM