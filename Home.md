윈도우 톰캣에 배포할 경우 변경사항

C:\apache-tomcat-10.1.13\conf\server.xml
===============================================

​

      <Host name="localhost"  appBase="webapps"
            unpackWARs="true" autoDeploy="true">
     
      <!--  추가 부분 --> 
       <Context docBase="Jungbo0122"  path="/"  reloadable="true"
         source="org.eclipse.jst.jee.server:Jungbo0122" />

        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="%h %l %u %t &quot;%r&quot; %s %b" />

      </Host>
    </Engine>
  </Service>
</Server>
