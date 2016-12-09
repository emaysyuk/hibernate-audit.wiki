# Deployment
Add the `hibernate-audit.jar` to your application classpath.

# Activation
## hibernate-audit version 2.x
Including the hibernate audit jar file will activate the hibernate audit listener. If you do not want to activate the listener but to include the jar file then add the following property in hibernate.properties

`com.googlecode.hibernate.audit.listener.autoRegister=false`

## hibernate-audit verion 1.x
Register `com.googlecode.hibernate.audit.listener.AuditListener` as a listerner to your session factory for the following events:

* post-insert
* post-update
* post-delete
* pre-collection-update
* pre-collection-remove
* post-collection-recreate

### Hibernate configuration:
```xml
<session-factory>

    ... application specific session factory properties...

    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="post-insert"/>
    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="post-update"/>
    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="post-delete"/>
    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="pre-collection-update"/>
    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="pre-collection-remove"/>
    <listener class="com.googlecode.hibernate.audit.listener.AuditListener"  type="post-collection-recreate"/>
</session-factory>
```

### Spring LocalSessionFactoryBean
```xml
<bean id="com.googlecode.hibernate.audit.listener.AuditListener" class="com.googlecode.hibernate.audit.listener.AuditListener" scope="singleton"/>

 <bean id="mySessionFactory" class="org.springframework.orm.hibernate3.LocalSessionFactoryBean">

   ... application specific session factory properties...

   <property name="eventListeners">
        <map>
            <entry key="post-insert">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
            <entry key="post-update">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
            <entry key="post-delete">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
            <entry key="pre-collection-update">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
            <entry key="pre-collection-remove">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
            <entry key="post-collection-recreate">
                <list>
                    <ref local="com.googlecode.hibernate.audit.listener.AuditListener" />
                </list>
            </entry>
          </map>
    </property>
</bean>
```

# HBA-Specific Properties

https://code.google.com/archive/p/hibernate-audit/wikis/HibernateAuditUserGuide.wiki
