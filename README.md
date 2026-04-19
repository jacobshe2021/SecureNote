# SecureNote

![SecureNote Banner](https://via.placeholder.com/1200x300?text=SecureNote+Encrypted+Notes)

## Overview
SecureNote is a modern, secure note-taking application designed to keep your private data safe with end-to-end encryption. Sync your notes securely across devices while maintaining full control over your data.

Built to prioritize user privacy without sacrificing usability, SecureNote offers a clean, intuitive interface and powerful features for both casual and professional users.

---

## Features
- End-to-end encrypted notes storage
- Cross-device synchronization via encrypted cloud
- Rich-text editing with markdown support
- Tagging and search for easy organization
- Offline access with automatic syncing
- Biometric and password protection

---

## Tech Stack
- **Frontend:** React, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database:** MongoDB with encrypted fields
- **Authentication:** JWT, OAuth 2.0
- **Encryption:** AES-256 symmetric encryption

---

## Installation
1. Clone the repository:
   
   ```bash
   git clone https://github.com/jacobshe2021/SecureNote.git
   cd SecureNote
   ```

2. Install dependencies for frontend and backend:
   
   ```bash
   cd client
   npm install
   cd ../server
   npm install
   ```

3. Configure environment variables:

   Create a `.env` file in `/server` with your MongoDB URI and JWT secrets.

4. Run the development servers:
   
   ```bash
   # In one terminal
   cd server
   npm run dev

   # In another terminal
   cd client
   npm start
   ```

---

## Usage
- Open http://localhost:3000 in your browser
- Register a new account or login with existing credentials
- Create, edit, and organize your encrypted notes
- Enable sync to keep notes updated across devices

---

## Screenshots

![Screenshot 1](https://via.placeholder.com/800x450?text=Dashboard+View)

![Screenshot 2](https://via.placeholder.com/800x450?text=Note+Editor)

![Screenshot 3](https://via.placeholder.com/800x450?text=Settings+and+Security)

---

## Contributing
Contributions are warmly welcomed! If you'd like to help improve SecureNote, please fork the repository and create a pull request.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

For major changes, please open an issue first to discuss what you would like to change.

---

## License
SecureNote is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author
Developed and maintained by [jacobshe2021](https://github.com/jacobshe2021)

Clone the repository: `git clone https://github.com/jacobshe2021/SecureNote.git`
