Hi, I'm Muhammad Yasin Al'Qadri. This is my GitHub, where I keep the projects
I'm building while studying Information Technology at Universitas Bina Sarana
Informatika.

Right now I'm most focused on two things: SoundWave, a concert ticketing
system, and backend-journey, a record of how I'm learning backend engineering.

SoundWave is a ticketing system where users pick a seat, pay through a payment
gateway, and receive a QR ticket that can be verified without an internet
connection. I built the backend in Node.js and Express with Firestore, and the
client in Flutter. The parts I care about most are the ones that are easy to get
wrong: seat booking runs inside an atomic transaction so two people cannot buy
the same seat, Midtrans webhooks are verified by signature before any order is
marked as paid, and every ticket is signed with Ed25519 so it cannot be forged.
The backend has a test suite covering pricing, stock, refunds, and notifications.

backend-journey is a 48-week plan toward a backend engineering internship. Each
week I publish what I built, what confused me, and what I got wrong. The plan
starts with JavaScript and HTTP, moves into Java and Spring Boot, and ends with
porting the SoundWave backend to Spring. It is public because the record of
learning turned out to be more useful than the result.

Before that I built two Laravel applications — a fire emergency reporting system
and a multi-role marketplace. That is where I learned PHP, MySQL, and how much of
a web application is really about permissions and state rather than features.
Neither is in the spotlight now, but they are the reason I can read a codebase
I did not write.

I'm interested in backend engineering, especially transactional correctness,
authentication, and payment systems. I'm looking for an internship starting
October 2027. If any of this is relevant to what you're working on, feel free to
reach out by email.

P.S. The SoundWave backend still runs behind a Cloudflare Tunnel rather than a
real host. That is the next thing on the list.
