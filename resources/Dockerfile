FROM balabit/syslog-ng:latest

# Copy custom syslog-ng configuration
COPY syslog-ng.conf /etc/syslog-ng/syslog-ng.conf

# Create necessary directories for logs
RUN mkdir -p /var/log/syslog-ng

# Expose standard syslog ports
EXPOSE 514/udp 514/tcp 601/tcp

# Set the entrypoint to run syslog-ng in foreground mode
ENTRYPOINT ["/usr/sbin/syslog-ng", "-F"]