# Decentralized Course Archive

A dApp for storing and sharing university course material on Ethereum and IPFS. Course files live on IPFS; their hashes, owners, visibility and access lists live in a Solidity contract. Users sign in with MetaMask, and the contract decides what each role can do.

The contract and the UI are written in French (function names such as `deposerCours`, UI labels), since the target users are students and teachers of a French-speaking institution.

## How it fits together

- **Contract** (`course-archive/contracts/CourseArchive.sol`, Solidity 0.8.0): four roles (`Aucun`, `Enseignant`, `Etudiant`, `Administrateur`), a registry of courses (title, IPFS hash, owner, public flag, study track), and per-course authorization lists.
- **Frontend** (`course-archive-frontend/`): React 19 app using `web3` 4.x and `ipfs-http-client`. Course files are opened through the Pinata IPFS gateway.
- **Audit trail**: state changes emit events (`CoursDepose`, `CoursModifie`, `CoursSupprime`, `AutorisationCoursModifiee`, `RoleMisAJour`, `FiliereAjoutee`, `FiliereSupprimee`, and others).

## What each role can do

| Role | Capabilities |
| :--- | :--- |
| Administrator | Initialize the admin account, add or remove study tracks (filieres), assign roles and tracks to addresses, edit or delete any course |
| Teacher | Upload courses, edit or delete own courses, grant or revoke access per address |
| Student | Browse and open public courses and courses they are authorized for |

The frontend components match these flows: `AdminPanel`, `TeacherPanel`, `TeacherList`, `CoursesList`, `FilierePage`, `MyCoursesPage`, `TransactionHistory`.

## Repository layout

```text
course-archive/             Truffle project
  contracts/CourseArchive.sol
  migrations/2_deploy_contracts.js
  test/course_archive.test.js
  truffle-config.js         "ganache" network on 127.0.0.1:7545
course-archive-frontend/    React app (Create React App)
  src/components/           Admin, teacher, courses, track and history views
  src/CourseArchive.json    Contract ABI used by the UI
package.json                Root dev tools: ganache, chai, OpenZeppelin test helpers
```

## Run it locally

Prerequisites: Node.js, npm, Truffle, Ganache (listening on port 7545), and the MetaMask browser extension.

```bash
git clone git@github.com:ind4x/decentralized-course-archive.git
cd decentralized-course-archive/course-archive
truffle migrate --reset
```

Then start the frontend:

```bash
cd ../course-archive-frontend
npm install
npm start
```

Open `http://localhost:3000` and point MetaMask at the Ganache RPC endpoint. If you redeploy the contract, make sure the frontend uses the new address and ABI (`src/CourseArchive.json`).

Contract tests are in `course-archive/test/course_archive.test.js`.

## License

MIT. See [LICENSE](LICENSE).

## Author

Youssef Fellah (ind4x_) - https://github.com/ind4x

## Collaborators

- dohaa46 - https://github.com/dohaa46
