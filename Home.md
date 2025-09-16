/*
Modernized React App with refreshed logo and UI styling
Now includes full sections: Products, Services, Workers, Recipes, Contact
- Modern flat logo (cow + tractor + GZDF text)
- Clean green/blue color scheme
- Softer rounded corners, shadow cards, more whitespace
- Polished table + form UI
- Worker attendance (present/absent)
- Recipes for customers
*/

import React, { useEffect, useState } from "react";

function LogoSVG({ className = "h-14 w-14" }) {
  return (
    <svg
      className={className}
      viewBox="0 0 120 80"
      xmlns="http://www.w3.org/2000/svg"
      role="img"
      aria-label="GZDF logo"
    >
      <title>GZDF - Gujjar Zari & Dairy Farm</title>
      <circle cx="60" cy="40" r="38" fill="#10B981" />
      <circle cx="45" cy="38" r="10" fill="#fff" />
      <circle cx="42" cy="36" r="2" fill="#0f172a" />
      <circle cx="48" cy="36" r="2" fill="#0f172a" />
      <circle cx="80" cy="50" r="6" fill="#0f172a" />
      <rect x="72" y="38" width="16" height="8" fill="#fff" rx="2" />
      <text x="60" y="75" fontSize="14" fontWeight="700" textAnchor="middle" fill="#fff">GZDF</text>
    </svg>
  );
}

export default function App() {
  const [booking, setBooking] = useState({ name: "", phone: "", service: "Tractor: Plough/Prepare", date: "", notes: "" });
  const [message, setMessage] = useState("");

  const [customers, setCustomers] = useState(() => {
    try {
      const raw = localStorage.getItem("gujjar_customers_v1");
      return raw ? JSON.parse(raw) : [];
    } catch (e) {
      return [];
    }
  });

  const [workers, setWorkers] = useState(() => {
    return [
      { name: "Ali", status: "Present" },
      { name: "Ahmed", status: "Absent" },
      { name: "Bilal", status: "Present" }
    ];
  });

  useEffect(() => {
    try {
      localStorage.setItem("gujjar_customers_v1", JSON.stringify(customers));
    } catch {}
  }, [customers]);

  const farm = {
    title: "Gujjar Dairy & Zari Farm, Muradabad",
    short: "Family-owned dairy, crop services & tractor work to help local farmers grow with ease.",
    father: "Anwar Gujjar",
    sons: ["Mudasir Gujjar", "Yasir Gujjar", "Jawad Gujjar", "Usman Gujjar"],
    owners: [
      { name: "Mudasar Anwar Gujjar", role: "Owner" },
      { name: "Usman Gujjar", role: "Co-owner" }
    ],
    phones: ["+92 300 2871706", "+92 300 5118485", "+92 300 8685948"],
    address: "Gujjar Zari & Dairy Farm, Gujjar Nagar, Multan, Punjab, Pakistan",
  };

  function handleBookingSubmit(e) {
    e.preventDefault();
    const record = {
      name: booking.name.trim(),
      phone: booking.phone.trim(),
      service: booking.service,
      date: booking.date || "",
      notes: booking.notes || "",
      createdAt: new Date().toISOString(),
    };
    setCustomers(prev => [...prev, record]);
    setMessage(`Thank you, ${record.name || "farmer"}! We saved your request.`);
    setBooking({ name: "", phone: "", service: "Tractor: Plough/Prepare", date: "", notes: "" });
    setTimeout(() => setMessage(""), 4000);
  }

  function deleteCustomer(index) {
    if (!confirm("Delete this customer record?")) return;
    setCustomers(prev => prev.filter((_, i) => i !== index));
  }

  function toggleWorkerStatus(index) {
    setWorkers(prev => prev.map((w, i) => i === index ? { ...w, status: w.status === "Present" ? "Absent" : "Present" } : w));
  }

  const recipes = [
    { title: "Lassi", desc: "Refreshing drink made from yogurt and water, served cold." },
    { title: "Desi Ghee Paratha", desc: "Crispy paratha fried in our pure desi ghee." },
    { title: "Milk Kheer", desc: "Traditional rice pudding made with our fresh milk." }
  ];

  return (
    <div className="min-h-screen bg-gray-50 text-gray-800 font-sans">
      <header className="bg-white shadow-sm">
        <div className="max-w-6xl mx-auto px-6 py-5 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <LogoSVG className="h-14 w-14" />
            <div>
              <h1 className="text-3xl font-bold text-emerald-700">{farm.title}</h1>
              <p className="text-sm text-gray-500">Anwar Gujjar property — Serving Muradabad & nearby villages</p>
            </div>
          </div>
          <nav className="space-x-5 text-sm font-medium text-gray-600">
            <a href="#products" className="hover:text-emerald-600">Products</a>
            <a href="#services" className="hover:text-emerald-600">Services</a>
            <a href="#workers" className="hover:text-emerald-600">Workers</a>
            <a href="#recipes" className="hover:text-emerald-600">Recipes</a>
            <a href="#book" className="hover:text-emerald-600">Book Tractor</a>
            <a href="#customers" className="hover:text-emerald-600">Customers</a>
            <a href="#contact" className="hover:text-emerald-600">Contact</a>
          </nav>
        </div>
      </header>

      <main className="max-w-6xl mx-auto px-6 py-12 space-y-16">
        {/* Products Section */}
        <section id="products">
          <h3 className="text-2xl font-bold mb-4">Our Products</h3>
          <div className="grid sm:grid-cols-2 md:grid-cols-3 gap-6">
            <div className="bg-white shadow rounded-xl p-4">
              <h4 className="font-semibold">Fresh Milk</h4>
              <p className="text-sm text-gray-600">Pure cow & buffalo milk, fresh daily.</p>
            </div>
            <div className="bg-white shadow rounded-xl p-4">
              <h4 className="font-semibold">Dairy Products</h4>
              <p className="text-sm text-gray-600">Yogurt, butter, desi ghee, paneer.</p>
            </div>
            <div className="bg-white shadow rounded-xl p-4">
              <h4 className="font-semibold">Crops</h4>
              <p className="text-sm text-gray-600">Seasonal wheat, rice, fodder.</p>
            </div>
          </div>
        </section>

        {/* Services Section */}
        <section id="services">
          <h3 className="text-2xl font-bold mb-4">Our Services</h3>
          <ul className="space-y-3">
            <li className="bg-white shadow rounded-xl p-4">Tractor services: ploughing, harrowing, leveling</li>
            <li className="bg-white shadow rounded-xl p-4">Dairy animal health check & supply</li>
            <li className="bg-white shadow rounded-xl p-4">Crop growth and advisory</li>
          </ul>
        </section>

        {/* Workers Section */}
        <section id="workers">
          <h3 className="text-2xl font-bold mb-4">Our Workers Attendance</h3>
          <div className="bg-white rounded-2xl shadow-md overflow-hidden">
            <table className="w-full text-sm">
              <thead className="bg-gray-100 text-gray-600">
                <tr>
                  <th className="p-3 text-left">Name</th>
                  <th className="p-3 text-left">Status</th>
                  <th className="p-3 text-left">Action</th>
                </tr>
              </thead>
              <tbody>
                {workers.map((w, i) => (
                  <tr key={i} className="hover:bg-gray-50 border-t">
                    <td className="p-3">{w.name}</td>
                    <td className="p-3">{w.status}</td>
                    <td className="p-3"><button onClick={() => toggleWorkerStatus(i)} className="text-emerald-600 text-xs hover:underline">Toggle</button></td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </section>

        {/* Recipes Section */}
        <section id="recipes">
          <h3 className="text-2xl font-bold mb-4">Recipes for Our Customers</h3>
          <div className="grid sm:grid-cols-2 md:grid-cols-3 gap-6">
            {recipes.map((r, i) => (
              <div key={i} className="bg-white shadow rounded-xl p-4">
                <h4 className="font-semibold">{r.title}</h4>
                <p className="text-sm text-gray-600">{r.desc}</p>
              </div>
            ))}
          </div>
        </section>

        {/* Booking Section */}
        <section id="book">
          <h3 className="text-2xl font-bold mb-4">Book Tractor / Request Service</h3>
          <div className="bg-white rounded-2xl shadow-md p-6">
            <form onSubmit={handleBookingSubmit} className="grid sm:grid-cols-2 gap-6">
              <input value={booking.name} onChange={e => setBooking({ ...booking, name: e.target.value })} placeholder="Customer Name" className="border rounded-lg px-3 py-2" />
              <input value={booking.phone} onChange={e => setBooking({ ...booking, phone: e.target.value })} placeholder="Phone" className="border rounded-lg px-3 py-2" />
              <select value={booking.service} onChange={e => setBooking({ ...booking, service: e.target.value })} className="border rounded-lg px-3 py-2">
                <option>Tractor: Plough/Prepare</option>
                <option>Tractor: Harrow/Level</option>
                <option>Dairy: Animal Visit</option>
                <option>Crop Advice</option>
              </select>
              <input type="date" value={booking.date} onChange={e => setBooking({ ...booking, date: e.target.value })} className="border rounded-lg px-3 py-2" />
              <textarea value={booking.notes} onChange={e => setBooking({ ...booking, notes: e.target.value })} placeholder="Notes (optional)" className="sm:col-span-2 border rounded-lg px-3 py-2" rows={3}></textarea>
              <button type="submit" className="sm:col-span-2 bg-emerald-600 text-white px-4 py-2 rounded-lg hover:bg-emerald-700 transition">Save Customer</button>
            </form>
            {message && <div className="mt-4 p-3 bg-emerald-50 border border-emerald-200 text-emerald-700 rounded-lg text-sm">{message}</div>}
          </div>
        </section>

        {/* Customers Section */}
        <section id="customers">
          <h3 className="text-2xl font-bold mb-4">Customer Records</h3>
          <div className="bg-white rounded-2xl shadow-md overflow-hidden">
            {customers.length === 0 ? (
              <p className="p-6 text-gray-500">No customers yet.</p>
            ) : (
              <table className="w-full text-sm">
                <thead className="bg-gray-100 text-gray-600">
                  <tr>
                    <th className="p-3 text-left">#</th>
                    <th className="p-3 text-left">Name</th>
                    <th className="p-3 text-left">Phone</th>
                    <th className="p-3 text-left">Service</th>
                    <th className="p-3 text-left">Date</th>
                    <th className="p-3 text-left">Notes</th>
                    <th className="p-3 text-left">Action</th>
                  </tr>
                </thead>
                <tbody>
                  {customers.map((c, i) => (
                    <tr key={i} className="hover:bg-gray-50 border-t">
                      <td className="p-3">{i + 1}</td>
                      <td className="p-3">{c.name}</td>
                      <td className="p-3">{c.phone}</td>
                      <td className="p-3">{c.service}</td>
                      <td className="p-3">{c.date}</td>
                      <td className="p-3">{c.notes}</td>
                      <td className="p-3"><button onClick={() => deleteCustomer(i)} className="text-red-600 text-xs hover:underline">Delete</button></td>
                    </tr>
                  ))}
                </tbody>
              </table>
            )}
          </div>
        </section>

        {/* Contact Section */}
        <section id="contact">
          <h3 className="text-2xl font-bold mb-4">Contact Us</h3>
          <div className="bg-white shadow rounded-xl p-6 space-y-2">
            <p><strong>Address:</strong> {farm.address}</p>
            <p><strong>Phone:</strong> {farm.phones.join(", ")}</p>
            <p><strong>Owner:</strong> {farm.owners.map(o => o.name).join(", ")}</p>
          </div>
        </section>
      </main>

      <footer className="bg-white border-t py-6">
        <div className="max-w-6xl mx-auto px-6 text-gray-500 text-sm flex flex-col md:flex-row justify-between items-center gap-2">
          <div>© {new Date().getFullYear()} Gujjar Dairy & Zari Farm — Anwar Gujjar property</div>
          <div>Made for Muradabad • Contact: {farm.phones[0]}</div>
          <div className="text-gray-400">Website made by Muhammad Gujjar</div>
        </div>
      </footer>
    </div>
  );
}

