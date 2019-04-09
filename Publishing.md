`export GPG_TTY=$(tty)`

`mvn install`

`mvn gpg:sign-and-deploy-file -DpomFile=target/excel-streaming-reader-2.2.0.pom -Dfile=target/excel-streaming-reader-2.2.0.jar -Dsources=target/excel-streaming-reader-2.2.0-sources.jar -Djavadoc=target/excel-streaming-reader-2.2.0-javadoc.jar -Durl=https://oss.sonatype.org/service/local/staging/deploy/maven2/ -DrepositoryId=sonatype-nexus-staging`