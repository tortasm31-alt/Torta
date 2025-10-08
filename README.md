# Torta
opt.id   tortas nose bbdvdxczzzzjdjyfbenhgndndkfnnsjhdnjfyfnendundjfnfyfbehfjwldjjdjdhf 
import React from "react"; import { motion } from "framer-motion"; import { Button } from "@/components/ui/button";

// Belix Hub para Midnight Chasers // Interfaz moderna con 4 funciones: // 1. Auto-Farmeo // 2. Atravesar objetos/carros // 3. AFK Mode // 4. Anti-Lag

export default function BelixHub() { const options = [ { id: 1, label: "Auto Farmeo", color: "bg-green-500/80" }, { id: 2, label: "Atravesar Objetos", color: "bg-blue-500/80" }, { id: 3, label: "Modo AFK", color: "bg-yellow-500/80" }, { id: 4, label: "Anti-Lag", color: "bg-purple-500/80" }, ];

const handleOptionClick = (option) => { console.log(${option.label} activado.); // Aquí puedes agregar la lógica real de cada función };

return ( <div className="w-full h-screen flex items-center justify-center bg-gradient-to-br from-slate-900 to-slate-700"> <motion.div drag dragMomentum={true} dragElastic={0.2} className="bg-white/40 backdrop-blur-lg rounded-3xl shadow-2xl p-6 w-80 border border-white/30" whileTap={{ scale: 0.98 }} > <h1 className="text-center text-2xl font-bold text-white mb-6 tracking-wide drop-shadow-lg"> Belix Hub </h1>

<div className="flex flex-col gap-3">
      {options.map((opt) => (
        <motion.button
          key={opt.id}
          whileTap={{ scale: 0.95 }}
          whileHover={{ scale: 1.03 }}
          onClick={() => handleOptionClick(opt)}
          className={`${opt.color} text-white font-semibold py-2 rounded-xl shadow-lg hover:shadow-xl transition-all`}
        >
          {opt.label}
        </motion.button>
      ))}
    </div>

    <p className="text-center text-white/70 text-xs mt-5 select-none">
      Midnight Chasers — by Belix
    </p>
  </motion.div>
</div>

); }

