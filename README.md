# [crypto-js-demo](https://crypto-js-demo.pages.dev)

> A web-based demonstration of encryption, decryption, and hashing using crypto-js library

## Demo

Live demo available at: https://crypto-js-demo.pages.dev

## Features

- **Encryption/Decryption**: Support for AES, DES, and Triple DES cipher algorithms
- **Hashing**: Support for multiple hash algorithms including:
  - MD5
  - SHA-1
  - SHA-2 (SHA-224, SHA-256, SHA-384, SHA-512)
  - SHA-3 (224, 256, 384, 512 bit output lengths)
  - RIPEMD-160
- **URL Encoding**: Automatic URL encoding of encrypted strings for safe transmission
- **Copy to Clipboard**: One-click copy functionality for all outputs

## Tech Stack

- [Svelte](https://svelte.dev/) - Frontend framework
- [Vite](https://vitejs.dev/) - Build tool
- [crypto-js](https://github.com/brix/crypto-js) - JavaScript library of crypto standards
- [Bootstrap](https://getbootstrap.com/) - CSS framework

## Development

```bash
# Install dependencies
bun install

# Start development server
bun run dev

# Build for production
bun run build

# Preview production build
bun run preview

# Format code
bun run format
```

## Security Considerations

- This is a client-side demonstration tool only
- Do not use the encrypted/hashed values for sensitive data in production
- Always use proper server-side encryption for sensitive data
- MD5 and SHA-1 are considered cryptographically weak - use SHA-256 or higher for security-critical applications

## Related

- [crypto-js](https://github.com/brix/crypto-js) - The underlying crypto library

## License

MIT © [Aung Myo Kyaw](https://github.com/AungMyoKyaw)
