import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { motion } from "framer-motion";

export default function LandingPage() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-green-600 to-blue-700 flex flex-col items-center justify-center p-6">
      {/* Hero Section */}
      <motion.div
        initial={{ opacity: 0, y: 50 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8 }}
        className="text-center text-white mb-10"
      >
        <h1 className="text-4xl md:text-6xl font-bold mb-4">Welcome to BaseBoole</h1>
        <p className="text-lg md:text-xl max-w-2xl mx-auto">
          The ultimate platform to explore, manage, and visualize your databases with ease. Sign up today and simplify your workflow.
        </p>
      </motion.div>

      {/* Features Section */}
      <motion.div
        initial={{ opacity: 0, scale: 0.9 }}
        animate={{ opacity: 1, scale: 1 }}
        transition={{ duration: 0.6, delay: 0.2 }}
        className="grid md:grid-cols-3 gap-6 max-w-5xl mb-12"
      >
        {[
          {
            title: "Intuitive UI",
            desc: "Easily manage and query your data with our modern, user-friendly interface.",
          },
          {
            title: "Powerful Insights",
            desc: "Generate real-time analytics and visualize your data with just a few clicks.",
          },
          {
            title: "Secure & Reliable",
            desc: "Your data is encrypted and stored with enterprise-grade security.",
          },
        ].map((feature, i) => (
          <Card key={i} className="p-6 rounded-2xl shadow-lg text-center">
            <h3 className="text-xl font-semibold mb-2">{feature.title}</h3>
            <p className="text-gray-600">{feature.desc}</p>
          </Card>
        ))}
      </motion.div>

      {/* Testimonials Section */}
      <motion.div
        initial={{ opacity: 0, y: 50 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6, delay: 0.3 }}
        className="max-w-5xl mb-12"
      >
        <h2 className="text-3xl font-bold text-center text-white mb-6">What Our Users Say</h2>
        <div className="grid md:grid-cols-3 gap-6">
          {[
            {
              name: "Alex Johnson",
              feedback: "BaseBoole completely changed the way I manage my data. It's fast and intuitive!",
            },
            {
              name: "Maria Chen",
              feedback: "The visualizations are amazing and the insights have helped my team make better decisions.",
            },
            {
              name: "James Lee",
              feedback: "Finally, a secure and reliable tool that simplifies database management.",
            },
          ].map((testimonial, i) => (
            <Card key={i} className="p-6 rounded-2xl shadow-lg bg-white">
              <p className="text-gray-700 mb-4">“{testimonial.feedback}”</p>
              <h4 className="text-lg font-semibold text-green-700">{testimonial.name}</h4>
            </Card>
          ))}
        </div>
      </motion.div>

      {/* FAQ Section */}
      <motion.div
        initial={{ opacity: 0, y: 50 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6, delay: 0.4 }}
        className="max-w-4xl mb-12"
      >
        <h2 className="text-3xl font-bold text-center text-white mb-6">Frequently Asked Questions</h2>
        <div className="space-y-4">
          {[
            {
              q: "Is BaseBoole free to use?",
              a: "Yes! We offer a free plan with core features. You can upgrade anytime for more advanced tools.",
            },
            {
              q: "Can I import my existing databases?",
              a: "Absolutely. BaseBoole supports imports from most popular database formats.",
            },
            {
              q: "How secure is my data?",
              a: "Your data is encrypted and stored with industry-standard security measures.",
            },
          ].map((faq, i) => (
            <Card key={i} className="p-6 rounded-2xl shadow-lg bg-white">
              <h3 className="text-lg font-semibold mb-2">{faq.q}</h3>
              <p className="text-gray-700">{faq.a}</p>
            </Card>
          ))}
        </div>
      </motion.div>

      {/* Pricing Section */}
      <motion.div
        initial={{ opacity: 0, y: 50 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.6, delay: 0.5 }}
        className="max-w-6xl mb-12"
      >
        <h2 className="text-3xl font-bold text-center text-white mb-6">Choose Your Plan</h2>
        <div className="grid md:grid-cols-3 gap-6">
          {[
            {
              plan: "Free",
              price: "$0",
              features: ["Basic Queries", "Data Import", "Community Support"],
            },
            {
              plan: "Pro",
              price: "$19/mo",
              features: ["Advanced Analytics", "Custom Dashboards", "Priority Support"],
            },
            {
              plan: "Enterprise",
              price: "Custom",
              features: ["Unlimited Databases", "Dedicated Manager", "24/7 Premium Support"],
            },
          ].map((pkg, i) => (
            <Card key={i} className="p-6 rounded-2xl shadow-lg bg-white text-center">
              <h3 className="text-2xl font-bold mb-2">{pkg.plan}</h3>
              <p className="text-3xl font-extrabold text-green-700 mb-4">{pkg.price}</p>
              <ul className="mb-4 space-y-2">
                {pkg.features.map((f, idx) => (
                  <li key={idx} className="text-gray-700">✔ {f}</li>
                ))}
              </ul>
              <Button className="w-full rounded-xl text-lg py-4 bg-green-600 hover:bg-green-700">
                {pkg.plan === "Free" ? "Get Started" : "Choose Plan"}
              </Button>
            </Card>
          ))}
        </div>
      </motion.div>

      {/* Registration Section */}
      <motion.div
        initial={{ opacity: 0, scale: 0.9 }}
        animate={{ opacity: 1, scale: 1 }}
        transition={{ duration: 0.6, delay: 0.6 }}
      >
        <Card className="w-full max-w-md shadow-2xl rounded-2xl">
          <CardContent className="p-6 space-y-4">
            <h2 className="text-2xl font-semibold text-center">Get Started with BaseBoole</h2>
            <input placeholder="Full Name" className="w-full p-3 border rounded-xl" />
            <input type="email" placeholder="Email Address" className="w-full p-3 border rounded-xl" />
            <input type="password" placeholder="Password" className="w-full p-3 border rounded-xl" />
            <Button className="w-full rounded-xl text-lg py-6 bg-green-600 hover:bg-green-700">
              Sign Up Free
            </Button>
            <p className="text-center text-sm text-gray-500">
              Already have an account? <a href="#" className="text-green-600 hover:underline">Login</a>
            </p>
          </CardContent>
        </Card>
      </motion.div>

      {/* Footer */}
      <footer className="mt-12 text-white text-sm text-center">
        © {new Date().getFullYear()} BaseBoole. All rights reserved.
      </footer>
    </div>
  );
}
