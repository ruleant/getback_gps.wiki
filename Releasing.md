# Set version

* In AndroidManifest.xml :

`android:versionCode="2"` (increment by 1)

`android:versionName="0.1"` (remove "-dev")

* In pom.xml

`<version>0.1</version>` (remove "-dev")

# Disable debugging

* In AndroidManifest.xml :

`<application android:debuggable="false">`

* In pom.xml

`<plugin>
   <artifactId>android-maven-plugin</artifactId>
   <configuration>
     <release>true</release>
   </ configuration>
</plugin>`