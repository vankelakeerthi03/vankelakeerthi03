<div align="center">

<a href="https://vankelakeerthi03.github.io/">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:090014,50:54158C,100:FF2E93&height=230&section=header&text=KEERTHI%20VANKELA&fontSize=44&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=SOFTWARE%20DEVELOPER%20%7C%20B.TECH%20CSE%20%2726&descSize=16&descAlignY=62" width="100%" alt="Keerthi Vankela Banner"/>
</a>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2400&pause=700&color=FF4DA6&center=true&vCenter=true&width=640&lines=Python+%7C+SQL+%7C+JavaScript+%7C+React;Building+Full-Stack+Web+Apps;Backend+Development+with+Django;Open+to+Software+Developer+Roles"/>

<br/>

<a href="https://vankelakeerthi03.github.io/">
  <img src="https://img.shields.io/badge/PORTFOLIO-FF2E93?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
</a>
<a href="mailto:vankelakeerthi0313@gmail.com">
  <img src="https://img.shields.io/badge/EMAIL-7B2CBF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/vankelakeerthi03">
  <img src="https://img.shields.io/badge/GITHUB-171515?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</a>

</div>

<br/>

<table>
  <tr>
    <td width="210" align="center" valign="middle">
      <img src="keerthi-neon-avatar.png" width="175" alt="Keerthi Vankela Avatar"/>
    </td>
    <td valign="middle">
      <h3>💜 About Me</h3>
      <p>
        I'm a <strong>B.Tech Computer Science &amp; Engineering graduate (2026)</strong> focused on building clean, practical web applications. I enjoy turning real-world workflows into responsive frontends and reliable backend APIs.
      </p>
      <ul>
        <li>💻 <strong>Core Focus:</strong> Full-stack web development &amp; backend engineering with Django</li>
        <li>🚀 <strong>Featured Build:</strong> <strong>MedEase</strong> — Online Medicine Shopping Platform</li>
        <li>🎯 <strong>Goal:</strong> Entry-level Software Developer role where I can ship and learn fast</li>
      </ul>
    </td>
  </tr>
</table>

---

## ⚡ Tech Stack

<div align="center">

**Languages &amp; Core**  
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-090014?style=for-the-badge&logo=python&logoColor=FF4DA6" alt="Python"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-090014?style=for-the-badge&logo=javascript&logoColor=F7DF1E" alt="JavaScript"/></a>
<a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/SQL-090014?style=for-the-badge&logo=mysql&logoColor=BC6FF1" alt="SQL"/></a>

<br/>

**Frameworks &amp; Markup**  
<a href="https://react.dev/"><img src="https://img.shields.io/badge/React-090014?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/></a>
<a href="https://www.djangoproject.com/"><img src="https://img.shields.io/badge/Django-090014?style=for-the-badge&logo=django&logoColor=44B78B" alt="Django"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-090014?style=for-the-badge&logo=html5&logoColor=E34F26" alt="HTML5"/></a>
<a href="https://developer.mozilla.org/en-US/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-090014?style=for-the-badge&logo=css3&logoColor=1572B6" alt="CSS3"/></a>

</div>

---

## 🚀 Featured Projects

<table>
  <tr>
    <td valign="top">
      <h3>💊 MedEase – Online Medicine Shopping Platform</h3>
      <p>
        An online pharmacy platform designed for browsing medicines, managing carts, placing orders, and tracking deliveries.
      </p>
      <ul>
        <li><strong>Catalog &amp; Discovery:</strong> Medicine browsing and search</li>
        <li><strong>Accounts:</strong> User authentication</li>
        <li><strong>Commerce Flow:</strong> Shopping cart, checkout, and pharmacy order management</li>
        <li><strong>Fulfillment:</strong> Order tracking</li>
      </ul>
      <p>
        <a href="https://github.com/vankelakeerthi03/MedEase">
          <img src="https://img.shields.io/badge/VIEW_SOURCE_CODE-FF2E93?style=for-the-badge&logo=github&logoColor=white" alt="View Source Code"/>
        </a>
      </p>
    </td>
    <td width="240" valign="top">
      <h4>Stack</h4>
      <code>Python</code> <code>Django</code><br/>
      <code>React</code> <code>SQL</code>
      <br/><br/>
      <details>
        <summary><strong>Interview Highlights</strong></summary>
        <br/>
        • Auth &amp; session/token flow<br/>
        • Cart-to-order relational schema<br/>
        • Order status transitions
      </details>
    </td>
  </tr>
</table>

<br/>

<table>
  <tr>
    <td valign="top">
      <h3>🌾 Farmer Web Application</h3>
      <p>
        A web application built to support agricultural workflows and practical day-to-day user interactions.
      </p>
      <p>
        <em>Update the repo link once published on GitHub.</em>
      </p>
    </td>
    <td width="240" valign="top">
      <h3>📇 Smart Contact Manager</h3>
      <p>
        A contact management app focused on organized CRUD operations, search, and clean UI workflows.
      </p>
      <p>
        <em>Update the repo link once published on GitHub.</em>
      </p>
    </td>
  </tr>
</table>

### 🧱 MedEase Architecture

```mermaid
flowchart LR
    UI["React Frontend<br/>Browse · Search · Cart · Tracking"]
    API["Django / DRF Backend<br/>Auth · Orders · Inventory API"]
    DB["SQL Database<br/>Users · Medicines · Cart · Orders"]

    UI <-->|"REST / JSON"| API
    API <-->|"ORM Queries"| DB
