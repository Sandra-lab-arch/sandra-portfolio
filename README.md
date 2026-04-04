import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";
import { Github, Download, Mail } from "lucide-react";

export default function Portfolio() {
  return (
    <div className="min-h-screen bg-gray-50 p-6 grid gap-6">
      
      {/* Header */}
      <motion.div
        initial={{ opacity: 0, y: -20 }}
        animate={{ opacity: 1, y: 0 }}
        className="text-center"
      >
        <img
          src="e7e5c7d5-3eb9-48cd-9b2d-adf6ceb4c19f.png"
          alt="Sandra Naomi Wasikenda"
          className="w-32 h-32 rounded-full mx-auto mb-4 object-cover"
        />

        <h1 className="text-3xl font-bold">Sandra Naomi Wasikenda</h1>

        <p className="text-gray-600">
          Electrical & Electronics Engineer | Telecommunications Enthusiast | Technology Innovator
        </p>

        <div className="flex justify-center gap-3 mt-4 flex-wrap">
          
          {/* CV */}
          <Button asChild>
            <a
              href="file:///C:/Users/Administrator.COM21-ENG-950/Documents/CV_SANDRA%20N%20WASIKENDA..pdf"
              target="_blank"
              rel="noopener noreferrer"
            >
              <Download className="w-4 h-4 mr-2" />
              SANDRA WASIKENDA CV
            </a>
          </Button>

          {/* Email */}
          <Button asChild variant="outline">
            <a href="mailto:sandra.wasikenda@gmail.com">
              <Mail className="w-4 h-4 mr-2" />
              Contact Me
            </a>
          </Button>

          {/* LinkedIn */}
          <Button asChild variant="outline">
            <a
              href="https://www.linkedin.com/in/sandra-wasikenda"
              target="_blank"
              rel="noopener noreferrer"
            >
              LinkedIn
            </a>
          </Button>

          {/* GitHub */}
          <Button asChild variant="outline">
            <a
              href="https://github.com/Sandra-lab-arch"
              target="_blank"
              rel="noopener noreferrer"
            >
              <Github className="w-4 h-4 mr-2" />
              GitHub
            </a>
          </Button>

        </div>
      </motion.div>

      {/* About */}
      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">About Me</h2>
          <p className="text-gray-700">
            I am a passionate Electrical and Electronics Engineer specializing in telecommunications and modern technology. I enjoy solving real-world problems, building efficient systems, and continuously learning emerging technologies.
          </p>
        </CardContent>
      </Card>

      {/* Skills */}
      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-2">Skills</h2>
          <ul className="grid grid-cols-2 md:grid-cols-3 gap-2 text-gray-700">
            <li>Networking</li>
            <li>Telecommunications Systems</li>
            <li>Cybersecurity Basics</li>
            <li>Signal Processing</li>
            <li>Embedded Systems</li>
            <li>Problem Solving</li>
          </ul>
        </CardContent>
      </Card>

      {/* Projects */}
      <Card>
        <CardContent className="p-6">
          <h2 className="text-xl font-semibold mb-4">Projects</h2>

          <div className="grid md:grid-cols-2 gap-4">

            {/* Project 1 */}
            <div className="border rounded-2xl p-4 shadow-sm">
              <h3 className="font-semibold">Cybersecurity Portfolio Website</h3>
              <p className="text-sm text-gray-600 mt-2">
                Built using React + Tailwind CSS, deployed on Vercel, includes responsive design, GitHub integration, and downloadable CV.
              </p>

              <div className="flex gap-2 mt-3 flex-wrap">
                <Button asChild size="sm">
                  <a
                    href="https://github.com/Sandra-lab-arch/sandra-portfolio"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    GitHub
                  </a>
                </Button>

                <Button asChild size="sm" variant="outline">
                  <a
                    href="https://sandra-portfolio-wxnd.vercel.app/"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    Live Demo
                  </a>
                </Button>
              </div>
            </div>

            {/* Project 2 */}
            <div className="border rounded-2xl p-4 shadow-sm">
              <h3 className="font-semibold">Network Simulation Lab</h3>
              <p className="text-sm text-gray-600 mt-2">
                Designed and simulated network topologies to analyze performance and security.
              </p>

              <div className="flex gap-2 mt-3 flex-wrap">
                <Button asChild size="sm">
                  <a
                    href="https://github.com/Sandra-lab-arch"
                    target="_blank"
                    rel="noopener noreferrer"
                  >
                    GitHub
                  </a>
                </Button>

                <Button asChild size="sm" variant="outline">
                  <a href="#">
                    Live Demo
                  </a>
                </Button>
              </div>
            </div>

          </div>
        </CardContent>
      </Card>

      {/* GitHub */}
      <Card>
        <CardContent className="p-6 flex justify-between items-center">
          <div>
            <h2 className="text-xl font-semibold">GitHub</h2>
            <p className="text-gray-600">
              Explore my repositories and contributions.
            </p>
          </div>
          <Button asChild>
            <a
              href="https://github.com/Sandra-lab-arch"
              target="_blank"
              rel="noopener noreferrer"
            >
              <Github className="w-4 h-4 mr-2" />
              Visit GitHub
            </a>
          </Button>
        </CardContent>
      </Card>

      {/* Footer */}
      <footer className="text-center text-gray-500 text-sm mt-6">
        © {new Date().getFullYear()} Sandra Naomi Wasikenda. All rights reserved.
      </footer>

    </div>
  );
}
