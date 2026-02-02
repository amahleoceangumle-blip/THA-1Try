# THA-1Try
no need for now
```jsx
import React, { useState, useEffect, useRef } from 'react';
import { Canvas, useFrame, useThree } from '@react-three/fiber';
import { OrbitControls, Text, Box, Sphere } from '@react-three/drei';
import * as THREE from 'three';

// Custom 3D rotating cubes component
function RotatingCubes() {
  const cubesRef = useRef([]);
  
  useFrame((state) => {
    cubesRef.current.forEach((cube, index) => {
      if (cube) {
        cube.rotation.x += 0.01 * (index % 2 === 0 ? 1 : -1);
        cube.rotation.y += 0.015 * (index % 3 === 0 ? 1 : -1);
      }
    });
  });

  const positions = [
    [-3, 2, -5], [2, -1, -4], [-1, -2, -6],
    [4, 1, -3], [-2, 3, -7], [1, -3, -5]
  ];

  const colors = [
    '#FF6B35', '#4ECDC4', '#45B7D1', 
    '#96CEB4', '#FFEAA7', '#DDA0DD'
  ];

  return (
    <group>
      {positions.map((pos, index) => (
        <Box
          key={index}
          ref={(el) => cubesRef.current[index] = el}
          position={pos}
          args={[0.8, 0.8, 0.8]}
        >
          <meshStandardMaterial 
            color={colors[index % colors.length]} 
            transparent 
            opacity={0.7}
            metalness={0.3}
            roughness={0.4}
          />
        </Box>
      ))}
    </group>
  );
}

// Floating spheres for dynamic background
function FloatingSpheres() {
  const spheresRef = useRef([]);
  
  useFrame((state) => {
    spheresRef.current.forEach((sphere, index) => {
      if (sphere) {
        sphere.position.y = Math.sin(state.clock.elapsedTime * 0.5 + index) * 0.5;
        sphere.rotation.x += 0.01;
        sphere.rotation.y += 0.01;
      }
    });
  });

  const positions = [
    [-8, 0, -10], [8, 0, -10], [0, 5, -12],
    [0, -5, -12], [-6, -4, -11], [6, 4, -11]
  ];

  return (
    <group>
      {positions.map((pos, index) => (
        <Sphere
          key={index}
          ref={(el) => spheresRef.current[index] = el}
          position={pos}
          args={[0.5, 16, 16]}
        >
          <meshStandardMaterial 
            color={index % 2 === 0 ? '#FF6B35' : '#4ECDC4'}
            transparent 
            opacity={0.3}
            emissive={index % 2 === 0 ? '#FF6B35' : '#4ECDC4'}
            emissiveIntensity={0.2}
          />
        </Sphere>
      ))}
    </group>
  );
}

// Main 3D scene component
function Scene() {
  const { camera } = useThree();
  
  useEffect(() => {
    camera.position.z = 15;
    camera.position.y = 2;
  }, [camera]);

  return (
    <>
      <ambientLight intensity={0.4} />
      <pointLight position={[10, 10, 10]} intensity={1} />
      <pointLight position={[-10, -10, -10]} intensity={0.5} color="#4ECDC4" />
      
      <RotatingCubes />
      <FloatingSpheres />
      
      <OrbitControls 
        enableZoom={false}
        enablePan={false}
        autoRotate={true}
        autoRotateSpeed={0.5}
        maxPolarAngle={Math.PI / 2.2}
        minPolarAngle={Math.PI / 2.8}
      />
    </>
  );
}

// Hero section with animated text
function HeroSection() {
  const [isVisible, setIsVisible] = useState(false);
  
  useEffect(() => {
    setIsVisible(true);
  }, []);

  return (
    <div className="relative min-h-screen flex items-center justify-center overflow-hidden bg-gradient-to-br from-gray-900 via-purple-900 to-gray-900">
      {/* 3D Canvas Background */}
      <div className="absolute inset-0 z-0">
        <Canvas camera={{ position: [0, 0, 15], fov: 75 }}>
          <Scene />
        </Canvas>
      </div>
      
      {/* Overlay gradient */}
      <div className="absolute inset-0 bg-gradient-to-t from-black/80 via-transparent to-transparent z-10"></div>
      
      {/* Content */}
      <div className="relative z-20 text-center px-6 max-w-6xl mx-auto">
        <motion.div
          initial={{ opacity: 0, y: 50 }}
          animate={{ opacity: isVisible ? 1 : 0, y: isVisible ? 0 : 50 }}
          transition={{ duration: 1, ease: "easeOut" }}
          className="mb-8"
        >
          <h1 className="text-5xl md:text-7xl font-bold mb-6 bg-gradient-to-r from-orange-400 via-teal-400 to-purple-400 bg-clip-text text-transparent">
            The Heemville Algorithm
          </h1>
          <p className="text-xl md:text-2xl text-gray-200 font-light leading-relaxed">
            Where South African youth find their voice, worth, and the courage to change their world
          </p>
        </motion.div>
        
        <motion.div
          initial={{ opacity: 0, scale: 0.8 }}
          animate={{ opacity: isVisible ? 1 : 0, scale: isVisible ? 1 : 0.8 }}
          transition={{ duration: 0.8, delay: 0.5, ease: "easeOut" }}
          className="flex flex-col sm:flex-row gap-4 justify-center"
        >
          <button className="px-8 py-4 bg-gradient-to-r from-orange-500 to-orange-600 hover:from-orange-600 hover:to-orange-700 text-white font-semibold rounded-full transform hover:scale-105 transition-all duration-300 shadow-lg hover:shadow-orange-500/25">
            Listen Now
          </button>
          <button className="px-8 py-4 bg-transparent border-2 border-teal-400 text-teal-400 hover:bg-teal-400 hover:text-gray-900 font-semibold rounded-full transform hover:scale-105 transition-all duration-300">
            Join the Movement
          </button>
        </motion.div>
      </div>
    </div>
  );
}

// About section with techy aesthetic
function AboutSection() {
  return (
    <section className="py-20 px-6 bg-gradient-to-b from-gray-900 to-purple-900/20">
      <div className="max-w-6xl mx-auto">
        <div className="grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <h2 className="text-4xl md:text-5xl font-bold mb-6 text-white">
              Decoding the <span className="text-orange-400">Struggle</span>, Amplifying the <span className="text-teal-400">Voice</span>
            </h2>
            <p className="text-lg text-gray-300 mb-6 leading-relaxed">
              The Heemville Algorithm isn't just another podcast—it's a digital sanctuary for South African youth navigating the complex intersection of technology, socioeconomic challenges, and personal identity.
            </p>
            <p className="text-lg text-gray-300 mb-8 leading-relaxed">
              We dive deep into the battles that define our generation: from township innovation to corporate boardrooms, from street protests to digital activism. This is where raw conversations meet revolutionary thinking.
            </p>
            <div className="flex flex-wrap gap-4">
              <span className="px-4 py-2 bg-orange-500/20 text-orange-400 rounded-full border border-orange-500/30">
                Socioeconomic Justice
              </span>
              <span className="px-4 py-2 bg-teal-500/20 text-teal-400 rounded-full border border-teal-500/30">
                Tech Innovation
              </span>
              <span className="px-4 py-2 bg-purple-500/20 text-purple-400 rounded-full border border-purple-500/30">
                Self-Worth Revolution
              </span>
            </div>
          </div>
          <div className="relative">
            <div className="bg-gradient-to-br from-orange-500/10 to-teal-500/10 p-8 rounded-2xl border border-gray-700/50 backdrop-blur-sm">
              <img 
                src="https://placehold.co/600x400/1a1a2e/4ecdc4?text=Tech+%26+Struggle+Visuals" 
                alt="Tech and socioeconomic struggle imagery"
                className="w-full h-80 object-cover rounded-xl shadow-2xl"
              />
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}

// Audience section with psychographic focus
function AudienceSection() {
  return (
    <section className="py-20 px-6 bg-gradient-to-b from-purple-900/20 to-gray-900">
      <div className="max-w-6xl mx-auto">
        <div className="text-center mb-16">
          <h2 className="text-4xl md:text-5xl font-bold mb-6 text-white">
            Built For <span className="text-gradient">You</span>
          </h2>
          <p className="text-xl text-gray-300 max-w-3xl mx-auto">
            Whether you're 16 or 36, if you're fighting for change and seeking your place in this complex world, this is your platform.
          </p>
        </div>
        
        <div className="grid md:grid-cols-2 gap-12">
          <div className="bg-gradient-to-br from-gray-800/50 to-orange-900/20 p-8 rounded-2xl border border-orange-500/30 backdrop-blur-sm">
            <div className="flex items-center mb-6">
              <div className="w-12 h-12 bg-orange-500 rounded-full flex items-center justify-center mr-4">
                <span className="text-2xl">👥</span>
              </div>
              <h3 className="text-2xl font-bold text-orange-400">Teenagers & Young Adults</h3>
            </div>
            <p className="text-gray-300 mb-4">
              You're at the forefront of change, armed with digital fluency and unapologetic authenticity. We amplify your voice and validate your struggles.
            </p>
            <ul className="space-y-2 text-gray-400">
              <li className="flex items-center">
                <span className="text-orange-400 mr-2">✓</span>
                Finding self-worth in a judgmental world
              </li>
              <li className="flex items-center">
                <span className="text-orange-400 mr-2">✓</span>
                Navigating education and opportunity gaps
              </li>
              <li className="flex items-center">
                <span className="text-orange-400 mr-2">✓</span>
                Using tech as a tool for social change
              </li>
            </ul>
          </div>
          
          <div className="bg-gradient-to-br from-gray-800/50 to-teal-900/20 p-8 rounded-2xl border border-teal-500/30 backdrop-blur-sm">
            <div className="flex items-center mb-6">
              <div className="w-12 h-12 bg-teal-500 rounded-full flex items-center justify-center mr-4">
                <span className="text-2xl">🔍</span>
              </div>
              <h3 className="text-2xl font-bold text-teal-400">30-40 Year Olds</h3>
            </div>
            <p className="text-gray-300 mb-4">
              You've seen the evolution but still feel the battle. We provide deeper insights into systemic challenges and personal transformation.
            </p>
            <ul className="space-y-2 text-gray-400">
              <li className="flex items-center">
                <span className="text-teal-400 mr-2">✓</span>
                Understanding the new generation's struggles
              </li>
              <li className="flex items-center">
                <span className="text-teal-400 mr-2">✓</span>
                Reconnecting with purpose and passion
              </li>
              <li className="flex items-center">
                <span className="text-teal-400 mr-2">✓</span>
                Mentoring while continuing to learn
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>
  );
}

// Call to action with strong messaging
function CTASection() {
  return (
    <section className="py-20 px-6 bg-gradient-to-r from-orange-600 via-purple-600 to-teal-600">
      <div className="max-w-4xl mx-auto text-center">
        <h2 className="text-4xl md:text-5xl font-bold mb-6 text-white">
          Your Voice. Your Worth. Your Algorithm.
        </h2>
        <p className="text-xl text-white/90 mb-8 leading-relaxed">
          This isn't just content consumption—it's community building, consciousness raising, and collective healing.
        </p>
        <div className="flex flex-col sm:flex-row gap-4 justify-center">
          <button className="px-8 py-4 bg-white text-purple-900 font-bold rounded-full transform hover:scale-105 transition-all duration-300 shadow-lg hover:shadow-white/25">
            Subscribe to the Podcast
          </button>
          <button className="px-8 py-4 bg-transparent border-2 border-white text-white hover:bg-white hover:text-purple-900 font-bold rounded-full transform hover:scale-105 transition-all duration-300">
            Share Your Story
          </button>
        </div>
      </div>
    </section>
  );
}

// Footer
function Footer() {
  return (
    <footer className="py-12 px-6 bg-gray-900 border-t border-gray-800">
      <div className="max-w-6xl mx-auto text-center">
        <h3 className="text-2xl font-bold text-white mb-4">The Heemville Algorithm</h3>
        <p className="text-gray-400 mb-6">
          Empowering South African youth through authentic conversation and digital innovation
        </p>
        <div className="flex justify-center space-x-6 text-gray-400">
          <span>📱 Spotify</span>
          <span>🎧 Apple Podcasts</span>
          <span>📺 YouTube</span>
          <span>💬 Instagram</span>
        </div>
        <p className="text-gray-500 mt-8 text-sm">
          © 2026 The Heemville Algorithm. All rights reserved. Made with ❤️ for South Africa.
        </p>
      </div>
    </footer>
  );
}

// Main App component
export default function App() {
  return (
    <div className="min-h-screen bg-gray-900">
      <HeroSection />
      <AboutSection />
      <AudienceSection />
      <CTASection />
      <Footer />
    </div>
  );
}
