// File: pages/index.js (for Next.js projects)
import Image from 'next/image'

export default function Home() {
  return (
    <main style={{fontFamily: 'Roboto, sans-serif'}}>
      <div style={{
        maxWidth: 700, margin: 'auto', padding: '2rem', background: '#fff', borderRadius: 12, boxShadow: '0 2px 12px #ddd'
      }}>
        {/* Profile Picture */}
        <div style={{display: 'flex', justifyContent: 'center'}}>
          <Image
            src="/profile.jpg" // Save the attached image as public/profile.jpg
            alt="Madhavan Byri Profile"
            width={180}
            height={240}
            style={{borderRadius: '12px', objectFit: 'cover'}}
          />
        </div>
        <h1 style={{textAlign: 'center', marginTop: '1rem'}}>Madhavan Byri</h1>
        <p style={{textAlign: 'center', fontSize: '1.2rem', color: '#555'}}>Cybersecurity Analyst Intern | Frontend Developer</p>
        <div style={{textAlign: 'center', marginTop: '1rem'}}>
          <a href="mailto:byrimadhavan67@gmail.com">Email</a> | 
          <a href="https://linkedin.com/in/madhavan-byri-50a166338" target="_blank" rel="noopener">LinkedIn</a> | 
          <a href="tel:+917981692314">Phone</a>
        </div>
        <section style={{marginTop: '2rem'}}>
          <h2>About Me</h2>
          <p>
            Highly motivated Cybersecurity Analyst Intern with a strong foundation in data analysis, machine learning, and risk management.
            Proven ability to develop security-focused, scalable solutions with an emphasis on threat detection and prevention.
            Experienced in collaborating with cross-functional teams to enhance organizational security posture.
          </p>
        </section>
        <section>
          <h2>Skills</h2>
          <ul>
            <li><b>Languages:</b> Python, C, SQL, Java, JavaScript, HTML, CSS</li>
            <li><b>Cybersecurity:</b> Nmap, IDPS, Wireshark</li>
            <li><b>Cloud Platforms:</b> AWS, Google Cloud</li>
            <li><b>Tools:</b> GitHub, AWS Cloud Architecting & Foundations</li>
          </ul>
        </section>
        <section>
          <h2>Education</h2>
          <b>SR University, Warangal (2022–2026)</b><br />
          B.Tech in Computer Science Engineering<br />
          Relevant Coursework: Data Structures, Algorithms, Computer Networks, Linux, Web Development<br />
          GPA: 7.0/10
        </section>
        <section>
          <h2>Projects & Research</h2>
          <ul>
            <li>First Information Report System in C (Jul 2023 – Sep 2023)</li>
            <li>Barcode Scanner Using Arduino (Jul 2023 – Sep 2023)</li>
            <li>Research: An Expedient Outlook of CyberHate Recognition (Aug 2024 – Dec 2024)</li>
          </ul>
        </section>
        <section>
          <h2>Certifications</h2>
          <ul>
            <li>AWS Academy Cloud Architecting (Jul – Sep 2024)</li>
            <li>AWS Academy Cloud Foundations (Jul – Sep 2024)</li>
            <li>Software Development Internship Program – Veto Studios (Jun – Jul 2024)</li>
          </ul>
        </section>
        <section>
          <h2>Affiliations</h2>
          Member, Cyber Security Society at SR University<br />
          AWS Academy Graduate
        </section>
        <section>
          <h2>Portfolio & Contact</h2>
          <a href="https://myportfolio-three-zeta-18.vercel.app" target="_blank" rel="noopener">Portfolio Website</a>
        </section>
      </div>
    </main>
  );
}
