# -2400031909--SkillInSemExam1
import React, { useState, useEffect } from 'react';
import './ResponsiveComponent.css';

const ResponsiveComponent = () => {
  const [isMobile, setIsMobile] = useState(window.innerWidth < 768);

  useEffect(() => {
    const handleResize = () => {
      setIsMobile(window.innerWidth < 768);
    };

    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return (
    <div className={`student-info ${isMobile ? 'vertical' : 'horizontal'}`}>
      <div className="info-item">Name: John Doe</div>
      <div className="info-item">ID: 2025A001</div>
      <div className="info-item">Course: React Development</div>
    </div>
  );
};

export default ResponsiveComponent;
.student-info {
  padding: 20px;
  font-family: Arial, sans-serif;
  gap: 15px;
}

.student-info.horizontal {
  display: flex;
  justify-content: space-around;
  align-items: center;
}

.student-info.vertical {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.info-item {
  background-color: #f2f2f2;
  padding: 10px 15px;
  border-radius: 8px;
}
