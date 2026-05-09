# flow
import React, { useState, useEffect } from 'react';

const NaturalGrowthApp = () => {
  // 1. エネルギー状態 E(t) の管理
  const [energy, setEnergy] = useState(0.5); 
  const [tasks, setTasks] = useState([
    { id: 1, name: "根本的研究・身体操作", mass: 2.0, priority: 0.9, deadline: 168 },
    { id: 2, name: "事務作業・CBT対策", mass: 1.0, priority: 0.3, deadline: 5 },
  ]);

  // 2. 最適なタスクを計算する数理エンジン
  const getRecommendation = () => {
    return tasks.map(task => {
      const pressure = 1 / (task.deadline + 0.1);
      // エネルギーが高い時は「根本(mass)×興味(priority)」
      // エネルギーが低い時は「圧力(pressure)」に従う最小作用の原理
      const suitability = energy > 0.6 
        ? (task.mass * task.priority) / (1 + pressure)
        : pressure * (2 - task.mass); 
      return { ...task, score: suitability };
    }).sort((a, b) => b.score - a.score)[0];
  };

  const bestTask = getRecommendation();

  return (
    <div className="p-6 bg-slate-900 text-white min-h-screen flex flex-col font-sans">
      <header className="mb-8">
        <h1 className="text-xl font-bold opacity-80">Natural Growth System</h1>
        <p className="text-xs text-slate-400">混沌を層流へ変換する</p>
      </header>

      {/* エネルギー入力（スライダー） */}
      <section className="mb-10 text-center">
        <label className="block text-sm mb-4">Current Energy: {Math.round(energy * 100)}%</label>
        <input 
          type="range" min="0" max="1" step="0.01" 
          value={energy} 
          onChange={(e) => setEnergy(parseFloat(e.target.value))}
          className="w-full h-2 bg-slate-700 rounded-lg appearance-none cursor-pointer accent-blue-500"
        />
        <div className="flex justify-between text-[10px] mt-2 text-slate-500">
          <span>Low (Maintenance)</span>
          <span>High (Creation)</span>
        </div>
      </section>

      {/* 推奨アクション（数理モデルの出力） */}
      <section className="flex-1 flex flex-col justify-center items-center border-y border-slate-800 py-10">
        <span className="text-xs text-blue-400 mb-2">Optimal Flow</span>
        <h2 className="text-3xl font-light text-center leading-tight">
          {bestTask.name}
        </h2>
        <div className="mt-6 px-4 py-1 rounded-full border border-slate-600 text-[10px] opacity-60">
          Density: {(energy * bestTask.mass).toFixed(2)}
        </div>
      </section>

      {/* 密度ログ */}
      <footer className="mt-8">
        <button className="w-full py-4 bg-blue-600 rounded-2xl font-bold active:scale-95 transition-transform">
          Start Action (記録開始)
        </button>
      </footer>
    </div>
  );
};

export default NaturalGrowthApp;
