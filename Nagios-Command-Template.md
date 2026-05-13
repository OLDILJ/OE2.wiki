

Ping Example:

define service {
    service_description     PING
    check_command           check_ping!100.0,20%!500.0,60%
}
