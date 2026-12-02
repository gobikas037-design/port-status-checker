import socket

# Common ports mapped to their standard services for clearer output
COMMON_SERVICES = {
    21: "FTP",
    22: "SSH",
    23: "Telnet",
    25: "SMTP",
    53: "DNS",
    80: "HTTP",
    110: "POP3",
    143: "IMAP",
    443: "HTTPS",
    3306: "MySQL",
    3389: "RDP",
    8080: "HTTP-Proxy",
}


def check_port(host: str, port: int, timeout: float = 2.0) -> tuple[bool, str]:
    """
    Attempts a TCP connection to the specified host and port.
    Returns (True, status_message) if open, or (False, status_message) otherwise.
    """
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
        sock.settimeout(timeout)
        try:
            result = sock.connect_ex((host, port))
            if result == 0:
                return True, "OPEN"
            return False, "CLOSED"
        except socket.gaierror:
            return False, "ERROR: Hostname could not be resolved."
        except socket.timeout:
            return False, "CLOSED / FILTERED (Connection timed out)"
        except OSError as err:
            return False, f"ERROR: {err}"


def main():
    print("=== Port Status Checker ===")
    host = input("Enter target host (press Enter for localhost / 127.0.0.1): ").strip()
    if not host:
        host = "127.0.0.1"

    port_input = input("Enter port number (1-65535): ").strip()
    if not port_input.isdigit():
        print("Error: Please enter a valid numeric port number.")
        return

    port = int(port_input)
    if not (1 <= port <= 65535):
        print("Error: Port number must be between 1 and 65535.")
        return

    service = COMMON_SERVICES.get(port, "Unknown / Custom Service")
    print(f"\nScanning {host} on port {port} ({service})...")

    is_open, status = check_port(host, port)
    print(f"Port {port} Status: {status}")

    if is_open:
        print("Note: An open port indicates an active service is listening for connections.")
    elif status == "CLOSED":
        print("Note: The target system actively refused the connection or no service is running on this port.")


if __name__ == "__main__":
    main()
