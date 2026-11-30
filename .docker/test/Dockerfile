FROM eclipse-temurin:17-jre

ENV SAXON_VERSION=12.10
ENV SAXON_DOWNLOAD_SHA1=1d6492dbfa32ddb2cd432fa3fbb940bf8137a5d2

RUN mkdir -p /saxon && \
    curl -fSL -o /saxon/saxon-he.jar \
      https://repo1.maven.org/maven2/net/sf/saxon/Saxon-HE/${SAXON_VERSION}/Saxon-HE-${SAXON_VERSION}.jar && \
    echo "${SAXON_DOWNLOAD_SHA1}  /saxon/saxon-he.jar" | sha1sum -c - && \
    chmod +x /saxon/saxon-he.jar

### install XMLResolver (required for XSpec schematron)
ENV XMLRESOLVER_VERSION=5.2.2
RUN curl -fSL -o /saxon/xmlresolver.jar \
    https://repo1.maven.org/maven2/org/xmlresolver/xmlresolver/${XMLRESOLVER_VERSION}/xmlresolver-${XMLRESOLVER_VERSION}.jar

### install XSpec
ENV XSPEC_VERSION=2.3.2
ENV XSPEC_HOME=/xspec

RUN curl -fSL -o xspec-${XSPEC_VERSION}.tar.gz \
      https://github.com/xspec/xspec/archive/refs/tags/v${XSPEC_VERSION}.tar.gz && \
    tar xvzf xspec-${XSPEC_VERSION}.tar.gz && \
    mv /xspec-${XSPEC_VERSION} /xspec && \
    rm xspec-${XSPEC_VERSION}.tar.gz

### remove bundled Saxon jars
RUN rm -f /xspec/java/saxon*.jar

### set classpath used by xspec.sh
ENV SAXON_CP="/saxon/saxon-he.jar:/saxon/xmlresolver.jar"

### copy project files for testing
COPY . /aggregator_mdx

### entrypoint
WORKDIR /aggregator_mdx
ENTRYPOINT ["/bin/bash", "/xspec/bin/xspec.sh"]
CMD ["-h"]
