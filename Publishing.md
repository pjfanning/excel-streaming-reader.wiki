`export GPG_TTY=$(tty)`

`./mvnw install`

`./mvnw gpg:sign-and-deploy-file -DpomFile=target/excel-streaming-reader-3.0.2.pom -Dfile=target/excel-streaming-reader-3.0.2.jar -Dsources=target/excel-streaming-reader-3.0.2-sources.jar -Djavadoc=target/excel-streaming-reader-3.0.2-javadoc.jar -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging`