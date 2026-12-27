<template>
  <div class="bg-gradient-to-br from-slate-50 to-slate-100 font-sans min-h-screen py-12 flex flex-col items-center justify-center">
    <!-- Loading Overlay -->
    <div 
      v-if="isLoading" 
      class="fixed inset-0 bg-black bg-opacity-60 flex items-center justify-center z-50 backdrop-blur-sm"
    >
      <div class="text-white text-xl font-semibold p-8 bg-slate-800 bg-opacity-90 rounded-xl shadow-2xl border border-slate-600">
        <div class="flex items-center space-x-3">
          <div class="w-6 h-6 border-3 border-white border-t-transparent rounded-full animate-spin"></div>
          <span>Generating Professional PDF Voucher...</span>
        </div>
      </div>
    </div>

    <!-- Main Content Card -->
    <div class="max-w-4xl w-full mx-auto px-6">
      <div class="bg-white rounded-2xl shadow-xl border border-slate-200 overflow-hidden">
        <!-- Header Section -->
        <div class="bg-gradient-to-r from-teal-600 to-teal-700 px-8 py-6">
          <h1 class="text-3xl font-bold text-white mb-2">Professional Booking Voucher Generator</h1>
          <p class="text-teal-100 text-lg">Generate beautiful, print-ready PDF vouchers using real booking data</p>
        </div>

        <!-- Content Section -->
        <div class="p-8">
          <!-- Booking Preview -->
          <div class="mb-8 p-6 bg-gradient-to-r from-teal-50 to-blue-50 rounded-xl border border-teal-200">
            <h3 class="text-lg font-semibold text-slate-800 mb-3">Current Booking Data</h3>
            <div class="grid md:grid-cols-2 gap-4 text-sm">
              <div>
                <span class="font-medium text-teal-700">Hotel:</span> 
                <span class="text-slate-700">{{ bookingData.hotel_details.name }}</span>
              </div>
              <div>
                <span class="font-medium text-teal-700">Room:</span> 
                <span class="text-slate-700">{{ bookingData.room_details.name }}</span>
              </div>
              <div>
                <span class="font-medium text-teal-700">Check-in:</span> 
                <span class="text-slate-700">{{ formatDate(bookingData.search_details.checkin) }}</span>
              </div>
              <div>
                <span class="font-medium text-teal-700">Check-out:</span> 
                <span class="text-slate-700">{{ formatDate(bookingData.search_details.checkout) }}</span>
              </div>
              <div>
                <span class="font-medium text-teal-700">Guests:</span> 
                <span class="text-slate-700">{{ getTotalGuests().total }} guest(s) ({{ getTotalGuests().adults }} adults, {{ getTotalGuests().children }} children)</span>
              </div>
              <div>
                <span class="font-medium text-teal-700">Total Amount:</span> 
                <span class="text-slate-700">{{ formatCurrency(bookingData.rate_details.payment.show_amount, bookingData.rate_details.payment.show_currency_code) }}</span>
              </div>
            </div>
          </div>

          <!-- Features Grid -->
          <div class="grid md:grid-cols-2 gap-6 mb-8">
            <div class="bg-slate-50 rounded-lg p-6 border border-slate-200">
              <div class="flex items-center mb-3">
                <div class="w-3 h-3 bg-teal-500 rounded-full mr-3"></div>
                <h3 class="font-semibold text-slate-800">Real Booking Data</h3>
              </div>
              <p class="text-slate-600 text-sm">Uses actual hotel information, room details, pricing, and guest data from your booking system.</p>
            </div>
            <div class="bg-slate-50 rounded-lg p-6 border border-slate-200">
              <div class="flex items-center mb-3">
                <div class="w-3 h-3 bg-teal-500 rounded-full mr-3"></div>
                <h3 class="font-semibold text-slate-800">Smart Tax Handling</h3>
              </div>
              <p class="text-slate-600 text-sm">Automatically processes included and non-included taxes with proper currency formatting.</p>
            </div>
            <div class="bg-slate-50 rounded-lg p-6 border border-slate-200">
              <div class="flex items-center mb-3">
                <div class="w-3 h-3 bg-teal-500 rounded-full mr-3"></div>
                <h3 class="font-semibold text-slate-800">Policy Integration</h3>
              </div>
              <p class="text-slate-600 text-sm">Includes hotel policies, amenities, payment methods, and cancellation terms.</p>
            </div>
            <div class="bg-slate-50 rounded-lg p-6 border border-slate-200">
              <div class="flex items-center mb-3">
                <div class="w-3 h-3 bg-teal-500 rounded-full mr-3"></div>
                <h3 class="font-semibold text-slate-800">Professional Layout</h3>
              </div>
              <p class="text-slate-600 text-sm">Clean design with hotel images, proper formatting, and multi-page support.</p>
            </div>
          </div>

          <!-- Action Button -->
          <button 
            @click="handleDownloadPdf" 
            :disabled="isLoading"
            class="w-full bg-gradient-to-r from-teal-600 to-teal-700 text-white font-semibold py-4 px-8 text-lg rounded-xl shadow-lg hover:from-teal-700 hover:to-teal-800 focus:outline-none focus:ring-4 focus:ring-teal-500/30 transition-all transform hover:scale-[1.02] disabled:bg-slate-400 disabled:cursor-not-allowed disabled:transform-none"
          >
            {{ isLoading ? 'Generating PDF...' : 'Generate Professional Voucher PDF' }}
          </button>

          <!-- Info Text -->
          <p class="text-center text-slate-500 text-sm mt-4">
            Generated PDF will include all booking details, policies, and pricing information in a professional format.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

const isLoading = ref(false);

// Real booking data from the provided JSON
const bookingData = ref({
  "rate_details": {
    "payment": {
      "all_taxes": [
        {
          "name": "city_tax",
          "amount": "780.66",
          "currency_code": "HNL",
          "included_by_supplier": false
        },
        {
          "name": "electricity_fee",
          "amount": "657.29",
          "currency_code": "INR",
          "included_by_supplier": true
        },
        {
          "name": "service_fee",
          "amount": "1455.21",
          "currency_code": "HNL",
          "included_by_supplier": false
        },
        {
          "name": "vat",
          "amount": "352.16",
          "currency_code": "HNL",
          "included_by_supplier": false
        }
      ],
      "show_amount": "25952.05",
      "included_taxes": [
        {
          "name": "electricity_fee",
          "amount": "657.29",
          "currency_code": "INR",
          "included_by_supplier": true
        }
      ],
      "non_included_taxes": [
        {
          "name": "city_tax",
          "amount": "780.66",
          "currency_code": "HNL",
          "included_by_supplier": false
        },
        {
          "name": "service_fee",
          "amount": "1455.21",
          "currency_code": "HNL",
          "included_by_supplier": false
        },
        {
          "name": "vat",
          "amount": "352.16",
          "currency_code": "HNL",
          "included_by_supplier": false
        }
      ],
      "show_currency_code": "INR",
      "is_free_cancellation": true,
      "cancellation_policies": [
        {
          "end_at": "2025-12-21T06:00:00",
          "start_at": null,
          "amount_show": "0.00",
          "amount_charge": "0.00",
          "commission_info": {
            "show": {
              "amount_net": "0.00",
              "amount_gross": "0.00",
              "amount_commission": "0.00"
            },
            "charge": {
              "amount_net": "0.00",
              "amount_gross": "0.00",
              "amount_commission": "0.00"
            }
          }
        },
        {
          "end_at": null,
          "start_at": "2025-12-21T06:00:00",
          "amount_show": "22567.00",
          "amount_charge": "256.00",
          "commission_info": {
            "show": {
              "amount_net": "22567.00",
              "amount_gross": "22567.00",
              "amount_commission": "0.00"
            },
            "charge": {
              "amount_net": "256.00",
              "amount_gross": "256.00",
              "amount_commission": "0.00"
            }
          }
        }
      ],
      "free_cancellation_utc": "2025-12-21T06:00:00",
      "cancellation_policy_text": "Free cancellation available"
    }
  },
  "room_details": {
    "meal": {
      "text": "Room Only",
      "icon_class": "fas fa-utensils"
    },
    "name": "6 Bedrooms Villa",
    "images": [
      "https://cdn.worldota.net/t/x500/extranet/c2/6a/c26ad3e0e12fe393d6f545851ed33c0d643ead28.jpeg"
    ],
    "amenities": [
      "private-bathroom"
    ],
    "beddingType": null
  },
  "hotel_details": {
    "name": "Test Hotel (Do Not Book) test",
    "address": "Avenida Roble, Frente al Mall Multiplaza, Tegucigalpa",
    "imageUrl": "https://cdn.worldota.net/t/1024x768/extranet/b5/d3/b5d3d33394494c68321246882c1bd93a6832dcd5.jpeg",
    "checkinTime": "14:00:00",
    "checkoutTime": "12:00:00",
    "payment_methods": [
      "visa",
      "maestro",
      "diners_club",
      "euro_master_card",
      "cash",
      "mir"
    ],
    "metapolicy_struct": [
      {
        "icon": "fas fa-baby-carriage",
        "name": "Cots & Cribs",
        "details": [
          "Cots (cribs) for infants are available free of charge."
        ]
      },
      {
        "icon": "fas fa-utensils",
        "name": "Meals",
        "details": [
          "Adult breakfast is available for an additional charge of USD 300 guest.",
          "Adult lunch is available for an additional charge of USD 500 guest."
        ]
      },
      {
        "icon": "fas fa-paw",
        "name": "Pet Policy",
        "details": [
          "Pets are allowed for an additional charge of USD 560 per room per stay."
        ]
      },
      {
        "icon": "fas fa-passport",
        "name": "Visa Support",
        "details": [
          "The hotel can provide assistance with visa applications to the embassy."
        ]
      },
      {
        "icon": "fas fa-shield-halved",
        "name": "Deposits",
        "details": [
          "A deposit of HNL 123 per room per stay is required upon arrival, payable by cash.",
          "A deposit for breakage of 20% of the booking total is required upon arrival.",
          "A deposit for key deposit of BAM 10 per room per stay is required upon arrival.",
          "A deposit for pet damage of TWD 5 per room per night is required upon arrival."
        ]
      },
      {
        "icon": "fas fa-calendar-times",
        "name": "No-Show Policy",
        "details": [
          "Please ensure check-in before 09:00 (after midday) on the day of arrival."
        ]
      },
      {
        "icon": "fas fa-parking",
        "name": "Parking",
        "details": [
          "Parking is available for an additional charge of USD 100 per car per night."
        ]
      },
      {
        "icon": "fas fa-bus-alt",
        "name": "Shuttle Service",
        "details": [
          "One-way shuttle service to/from the train station is available for an additional charge of EUR 100 trip.",
          "One-way shuttle service to/from the airport is available for an additional charge of EUR 200 trip.",
          "Shuttle service to/from the airport/train station is included."
        ]
      },
      {
        "icon": "fas fa-child-reaching",
        "name": "Children Accommodation",
        "details": [
          "For children aged 0 to 3, an extra bed is available for an additional charge of CHF 500 child.",
          "For children aged 4 to 9, an extra bed is available for an additional charge of ALL 700 child.",
          "For children aged 10 to 12, an extra bed is available free of charge."
        ]
      },
      {
        "icon": "fas fa-wifi",
        "name": "Internet Access",
        "details": [
          "Internet throughout the hotel is available free of charge.",
          "Internet in rooms is available for an additional charge of USD 1 per hour."
        ]
      },
      {
        "icon": "fas fa-bed",
        "name": "Extra Beds",
        "details": [
          "Extra beds for adults are available free of charge."
        ]
      },
      {
        "icon": "fas fa-utensils",
        "name": "Children Meals",
        "details": [
          "Breakfast for children aged 0 to 5 is available for an additional charge of USD 200 child.",
          "Breakfast for children aged 6 to 12 is available for an additional charge of USD 400 child."
        ]
      }
    ]
  },
  "search_details": {
    "guests": [
  [
    {
      "age": null,
      "is_child": false,
      "last_name": "Bansal",
      "first_name": "Samarth"
    },
    {
      "age": null,
      "is_child": false,
      "last_name": "Bansal",
      "first_name": "Samarth"
    }
  ],
  [
    {
      "age": null,
      "is_child": false,
      "last_name": "Bansal",
      "first_name": "Samarth"
    },
    {
      "age": null,
      "is_child": false,
      "last_name": "Bansal",
      "first_name": "Samarth"
    },
    {
      "age": 7,
      "is_child": true,
      "last_name": "Bansal",
      "first_name": "Samarth"
    }
  ]
],
    "checkin": "2025-12-21",
    "checkout": "2025-12-22"
  }
});

// Utility functions
const formatDate = (dateString) => {
  const date = new Date(dateString);
  return date.toLocaleDateString('en-GB', {
    day: '2-digit',
    month: '2-digit',
    year: 'numeric'
  });
};

const formatCurrency = (amount, currencyCode) => {
  const numAmount = parseFloat(amount);
  return new Intl.NumberFormat('en-IN', {
    style: 'currency',
    currency: currencyCode,
    minimumFractionDigits: 2
  }).format(numAmount);
};

const getTotalGuests = () => {
  const rooms = bookingData.value.search_details.guests || [];
  const flat = rooms.flat();
  const total = flat.length;
  const adults = flat.filter(g => !g.is_child).length;
  const children = flat.filter(g => g.is_child).length;
  return { total, adults, children };
};


const calculateStayDuration = () => {
  const checkin = new Date(bookingData.value.search_details.checkin);
  const checkout = new Date(bookingData.value.search_details.checkout);
  const diffTime = Math.abs(checkout - checkin);
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
  return `${diffDays} Night(s)`;
};

const formatTime = (timeString) => {
  if (!timeString) return '';
  const [hours, minutes] = timeString.split(':');
  const hour = parseInt(hours);
  const ampm = hour >= 12 ? 'PM' : 'AM';
  const displayHour = hour % 12 || 12;
  return `${displayHour}:${minutes} ${ampm}`;
};

// helper: convert external image URL to dataURL (base64)
const fetchImageAsDataUrl = async (url) => {
  try {
    const res = await fetch(url, { mode: 'cors' });
    if (!res.ok) throw new Error('Image fetch failed: ' + res.status);
    const blob = await res.blob();
    return await new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onerror = () => reject(new Error('Failed to read blob as dataURL'));
      reader.onloadend = () => resolve(reader.result);
      reader.readAsDataURL(blob);
    });
  } catch (err) {
    console.warn('Could not fetch image for PDF header:', err);
    return null;
  }
};

const handleDownloadPdf = async () => {
  isLoading.value = true;
  try {
    // load hotel image
    const hotelImageDataUrl = await fetchImageAsDataUrl(bookingData.value.hotel_details.imageUrl);

    // NEW: fetch first room image (if any)
    const roomImgUrl = bookingData.value.room_details.images && bookingData.value.room_details.images[0];
    const roomImageDataUrl = roomImgUrl ? await fetchImageAsDataUrl(roomImgUrl) : null;

    
    const { jsPDF } = await import('jspdf');
    await new Promise(resolve => setTimeout(resolve, 50)); // small UX pause

    const doc = new jsPDF('p', 'mm', 'a4');
    const PAGE_WIDTH = doc.internal.pageSize.getWidth();
    const PAGE_HEIGHT = doc.internal.pageSize.getHeight();
    const LEFT_MARGIN = 18;
    const RIGHT_MARGIN = 18;
    const TOP_MARGIN = 18;
    const BOTTOM_MARGIN = 16;
    const CONTENT_WIDTH = PAGE_WIDTH - LEFT_MARGIN - RIGHT_MARGIN;

    // Colors
    const TEAL_PRIMARY = '#149E94';
    const TEAL_DARK = '#0F766E';
    const WHITE = '#FFFFFF';
    const DARK_TEXT = '#1F2937';
    const MEDIUM_TEXT = '#4B5563';
    const BORDER_COLOR = '#E5E7EB';
    const TABLE_ROW_ALT = '#F8FFFE';
    const PURPLE_LINE = '#E9D5FF';

    let y = TOP_MARGIN;
    let currentPage = 1;

    // Utility: check page break
    const checkPageBreak = (requiredHeight, onNewPage = null) => {
      if (y + requiredHeight > PAGE_HEIGHT - BOTTOM_MARGIN) {
        doc.addPage();
        currentPage++;
        y = TOP_MARGIN;
        if (typeof onNewPage === 'function') onNewPage();
        return true;
      }
      return false;
    };

    // Generate confirmation number
    const confirmationNumber = 'HTL-' + Math.random().toString(36).substr(2, 6).toUpperCase();

    // Draw main hero header
    const drawHeroHeader = () => {
      // big teal rectangle at top
      doc.setFillColor(TEAL_PRIMARY);
      doc.rect(LEFT_MARGIN - 5, y - 6, PAGE_WIDTH - (LEFT_MARGIN - 5) - RIGHT_MARGIN + 5, 42, 'F');

      // Branding left
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(16);
      doc.setTextColor(WHITE);
      doc.text("Hotel", LEFT_MARGIN + 2, y + 6);
      doc.text("Booking", LEFT_MARGIN + 2, y + 16);

      // Hotel name
      doc.setFontSize(18);
      const hotelName = bookingData.value.hotel_details.name;
      const truncatedName = hotelName.length > 30 ? hotelName.substring(0, 30) + '...' : hotelName;
      doc.text(truncatedName, LEFT_MARGIN + 2, y + 32);

      // Hotel image on right
      const imgX = PAGE_WIDTH - RIGHT_MARGIN - 36;
      const imgY = y + 2;
      const imgW = 36;
      const imgH = 36;

      if (hotelImageDataUrl) {
        try {
          doc.addImage(hotelImageDataUrl, imgX, imgY, imgW, imgH);
        } catch (err) {
          // fallback to white rectangle
          doc.setFillColor(WHITE);
          doc.rect(imgX, imgY, imgW, imgH, 'F');
          doc.setDrawColor(BORDER_COLOR);
          doc.setLineWidth(0.5);
          doc.rect(imgX, imgY, imgW, imgH);
        }
      } else {
        doc.setFillColor(WHITE);
        doc.rect(imgX, imgY, imgW, imgH, 'F');
        doc.setDrawColor(BORDER_COLOR);
        doc.setLineWidth(0.5);
        doc.rect(imgX, imgY, imgW, imgH);
      }

      y += 50;
    };

    // Draw contact bar
    const drawContactBar = () => {
      doc.setFillColor(TEAL_DARK);
      doc.rect(LEFT_MARGIN - 5, y - 6, PAGE_WIDTH - (LEFT_MARGIN - 5) - RIGHT_MARGIN + 5, 12, 'F');

      doc.setFont('helvetica', 'normal');
      doc.setFontSize(9);
      doc.setTextColor(WHITE);

      // Address (wrap if long)
      const addressLines = doc.splitTextToSize(bookingData.value.hotel_details.address || '', PAGE_WIDTH / 2 - LEFT_MARGIN - 10);
      doc.text(addressLines, LEFT_MARGIN + 2, y);

      // Phone & Email below address
      let contactY = y + addressLines.length * 4;
      const phone = bookingData.value.hotel_details.phone || '';
      const email = bookingData.value.hotel_details.email || '';
      if (phone) {
        doc.text(`Phone: ${phone}`, LEFT_MARGIN + 2, contactY);
        contactY += 6;
      }
      if (email) {
        doc.text(`Email: ${email}`, LEFT_MARGIN + 2, contactY);
        contactY += 6;
      }

      // Confirmation number on the right
      doc.text(`Confirmation: ${confirmationNumber}`, PAGE_WIDTH - RIGHT_MARGIN, y, { align: 'right' });

      y = contactY + 6;

      // purple line
      doc.setDrawColor(PURPLE_LINE);
      doc.setLineWidth(1);
      doc.line(LEFT_MARGIN, y - 4, PAGE_WIDTH - RIGHT_MARGIN, y - 4);
      y += 6;
    };


    // Draw section heading
    // Replace your drawSectionHeading with this version
    const drawSectionHeading = (title, reserveHeight = 0) => {
      // assume heading takes ~12-16mm vertical; add small buffer
      const headingHeight = 14;
      // check there's enough room for heading + the reserved content
      checkPageBreak(headingHeight + reserveHeight);
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(16);
      doc.setTextColor(DARK_TEXT);
      doc.text(title, LEFT_MARGIN, y);
      y += headingHeight;
    };


    // Draw booking details
    const drawBookingDetails = () => {
  // Estimate the height that the heading + this block will need:
  // heading (14) + image height (30) + a bit of padding -> reserve ~50
  drawSectionHeading('Booking Details', 50);

  const leftColX = LEFT_MARGIN;
  const rightColX = LEFT_MARGIN + 90;

  // check page break for the booking block itself (image + first lines)
  checkPageBreak(60);

  // Room image (if available)
  const imgW = 45;
  const imgH = 45;
  const imgX = LEFT_MARGIN;
  const imgY = y;
  if (roomImageDataUrl) {
    try {
      doc.addImage(roomImageDataUrl, imgX, imgY, imgW, imgH);
    } catch (err) {
      // fallback rectangle (in case of addImage error)
      doc.setFillColor(WHITE);
      doc.rect(imgX, imgY, imgW, imgH, 'F');
      doc.setDrawColor(BORDER_COLOR);
      doc.setLineWidth(0.5);
      doc.rect(imgX, imgY, imgW, imgH);
    }
  } else {
    // placeholder box
    doc.setFillColor('#FFFFFF');
    doc.rect(imgX, imgY, imgW, imgH, 'F');
    doc.setDrawColor(BORDER_COLOR);
    doc.setLineWidth(0.5);
    doc.rect(imgX, imgY, imgW, imgH);
  }

  // Text block sits to the right of the image; align top with imageY
  const textX = imgX + imgW + 8;
  let blockY = imgY + 6; // a little padding top inside the image row

  doc.setFont('helvetica', 'normal');
  doc.setFontSize(10);
  doc.setTextColor(MEDIUM_TEXT);

  // Hotel / Room summary
  doc.text('Hotel:', textX, blockY);
  doc.setFont('helvetica', 'bold');
  doc.setTextColor(DARK_TEXT);
  doc.text(bookingData.value.hotel_details.name || '-', textX + 28, blockY);
  blockY += 8;

  doc.setFont('helvetica', 'normal');
  doc.setTextColor(MEDIUM_TEXT);
  doc.text('Room:', textX, blockY);
  doc.setFont('helvetica', 'bold');
  doc.setTextColor(DARK_TEXT);
  doc.text(bookingData.value.room_details.name || '-', textX + 28, blockY);
  blockY += 8;

  // Check-in / Check-out
  doc.setFont('helvetica', 'normal');
  doc.setTextColor(MEDIUM_TEXT);
  doc.text(`Check-in: ${formatDate(bookingData.value.search_details.checkin)}`, textX, blockY);
  doc.text(`Check-out: ${formatDate(bookingData.value.search_details.checkout)}`, textX + 80, blockY);
  blockY += 8;

  // Stay duration
  doc.setFont('helvetica', 'bold');
  doc.setTextColor(DARK_TEXT);
  doc.text(`Duration: ${calculateStayDuration()}`, textX, blockY);
  blockY += 10;

  // Move y under the image block (whichever is lower)
  y = Math.max(y + imgH, blockY) + 8;
};


    // Draw guest information
    const drawGuestInfo = () => {
      drawSectionHeading('Guest Information');

      const rooms = bookingData.value.search_details.guests || [];

      // estimate height: header +  room blocks
      checkPageBreak(20);

      rooms.forEach((roomGuests, roomIndex) => {
        // Room header
        const roomNumber = roomIndex + 1;
        const adultsInRoom = (roomGuests || []).filter(g => !g.is_child).length;
        const childrenInRoom = (roomGuests || []).filter(g => g.is_child).length;

        checkPageBreak(16);
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(11);
        doc.setTextColor(TEAL_PRIMARY);
        doc.text(`Room ${roomNumber} — ${adultsInRoom} adult(s), ${childrenInRoom} child(ren)`, LEFT_MARGIN, y);
        y += 8;

        // List guests in this room
        (roomGuests || []).forEach((guest, gIndex) => {
          checkPageBreak(10);
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(10);
          doc.setTextColor(MEDIUM_TEXT);

          const labelX = LEFT_MARGIN;
          const nameX = LEFT_MARGIN + 30;
          const typeX = LEFT_MARGIN + 120;

          doc.text(`G${roomNumber}.${gIndex + 1}:`, labelX, y);

          // Build display name (fallbacks)
          const first = guest.first_name || '';
          const last = guest.last_name || '';
          const displayName = `${first} ${last}`.trim() || '—';

          doc.setFont('helvetica', 'bold');
          doc.setTextColor(DARK_TEXT);
          doc.text(displayName, nameX, y);

          doc.setFont('helvetica', 'normal');
          doc.setTextColor(MEDIUM_TEXT);
          const typeText = guest.is_child ? `Child${guest.age ? ` (age ${guest.age})` : ''}` : 'Adult';
          doc.text(typeText, typeX, y);

          y += 8;
        });

        y += 6;
      });

      y += 6;
    };


    // Draw pricing information
    const drawPricingInfo = () => {
      drawSectionHeading('Pricing Details');
      
      const payment = bookingData.value.rate_details.payment;
      
      checkPageBreak(80);

      // Total amount
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(12);
      doc.setTextColor(DARK_TEXT);
      doc.text('Total Amount:', LEFT_MARGIN, y);
      doc.text(formatCurrency(payment.show_amount, payment.show_currency_code), PAGE_WIDTH - RIGHT_MARGIN, y, { align: 'right' });
      y += 15;

      // Included taxes
      if (payment.included_taxes && payment.included_taxes.length > 0) {
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(11);
        doc.setTextColor(MEDIUM_TEXT);
        doc.text('Included Taxes:', LEFT_MARGIN, y);
        y += 8;

        payment.included_taxes.forEach(tax => {
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(10);
          doc.text(`• ${tax.name.replace('_', ' ').toUpperCase()}`, LEFT_MARGIN + 5, y);
          doc.text(formatCurrency(tax.amount, tax.currency_code), PAGE_WIDTH - RIGHT_MARGIN, y, { align: 'right' });
          y += 6;
        });
        y += 8;
      }

      // Non-included taxes
      if (payment.non_included_taxes && payment.non_included_taxes.length > 0) {
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(11);
        doc.setTextColor(MEDIUM_TEXT);
        doc.text('Additional Taxes (to be paid at hotel):', LEFT_MARGIN, y);
        y += 8;

        payment.non_included_taxes.forEach(tax => {
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(10);
          doc.text(`• ${tax.name.replace('_', ' ').toUpperCase()}`, LEFT_MARGIN + 5, y);
          doc.text(formatCurrency(tax.amount, tax.currency_code), PAGE_WIDTH - RIGHT_MARGIN, y, { align: 'right' });
          y += 6;
        });
        y += 8;
      }

      // Cancellation policy
      if (payment.is_free_cancellation) {
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(11);
        doc.setTextColor(TEAL_PRIMARY);
        doc.text('✓ Free Cancellation Available', LEFT_MARGIN, y);
        y += 8;
        
        if (payment.free_cancellation_utc) {
          const cancelDate = new Date(payment.free_cancellation_utc);
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(9);
          doc.setTextColor(MEDIUM_TEXT);
          doc.text(`Free cancellation until: ${cancelDate.toLocaleDateString()} ${cancelDate.toLocaleTimeString()}`, LEFT_MARGIN + 5, y);
          y += 6;
        }
        y += 8;
      }
    };

    // Draw hotel policies
    const drawHotelPolicies = () => {
      const policies = bookingData.value.hotel_details.metapolicy_struct;
      if (!policies || policies.length === 0) return;

      drawSectionHeading('Hotel Policies & Information');

      policies.forEach(policy => {
        checkPageBreak(25);
        
        doc.setFont('helvetica', 'bold');
        doc.setFontSize(11);
        doc.setTextColor(TEAL_PRIMARY);
        doc.text(policy.name, LEFT_MARGIN, y);
        y += 8;

        policy.details.forEach(detail => {
          // Clean HTML tags from detail
          const cleanDetail = detail.replace(/<\/?b>/g, '').replace(/<[^>]*>/g, '');
          const lines = doc.splitTextToSize(cleanDetail, CONTENT_WIDTH - 10);
          
          checkPageBreak(lines.length * 4 + 6);
          
          doc.setFont('helvetica', 'normal');
          doc.setFontSize(9);
          doc.setTextColor(DARK_TEXT);
          
          // Draw bullet point
          doc.circle(LEFT_MARGIN + 3, y - 1.5, 0.8, 'F');
          doc.text(lines, LEFT_MARGIN + 8, y);
          
          y += lines.length * 4 + 4;
        });
        
        y += 6;
      });
    };

    // Draw payment methods
    const drawPaymentMethods = () => {
      const paymentMethods = bookingData.value.hotel_details.payment_methods;
      if (!paymentMethods || paymentMethods.length === 0) return;

      checkPageBreak(30);
      
      drawSectionHeading('Accepted Payment Methods');
      
      doc.setFont('helvetica', 'normal');
      doc.setFontSize(10);
      doc.setTextColor(DARK_TEXT);
      
      const methodsText = paymentMethods.map(method => 
        method.replace('_', ' ').replace(/\b\w/g, l => l.toUpperCase())
      ).join(', ');
      
      const lines = doc.splitTextToSize(methodsText, CONTENT_WIDTH);
      doc.text(lines, LEFT_MARGIN, y);
      y += lines.length * 4 + 10;
    };

    // Draw amenities
    const drawAmenities = () => {
      const amenities = bookingData.value.room_details.amenities;
      if (!amenities || amenities.length === 0) return;

      checkPageBreak(30);
      
      drawSectionHeading('Room Amenities');
      
      doc.setFont('helvetica', 'normal');
      doc.setFontSize(10);
      doc.setTextColor(DARK_TEXT);
      
      amenities.forEach(amenity => {
        const amenityText = amenity.replace(/-/g, ' ').replace(/\b\w/g, l => l.toUpperCase());
        doc.text(`• ${amenityText}`, LEFT_MARGIN, y);
        y += 6;
      });
      
      y += 10;
    };

    // Footer renderer (draw on every page)
    const drawFooterOnPage = (pageNum, total) => {
      doc.setPage(pageNum);
      const footerY = PAGE_HEIGHT - 12;
      doc.setFillColor(TEAL_PRIMARY);
      doc.rect(0, footerY - 5, PAGE_WIDTH, 15, 'F');
      doc.setFont('helvetica', 'bold');
      doc.setFontSize(11);
      doc.setTextColor(WHITE);
      doc.text("Hotel Booking Voucher", PAGE_WIDTH / 2, footerY + 2, { align: 'center' });

      // Page number on right
      doc.setFont('helvetica', 'normal');
      doc.setFontSize(8);
      doc.text(`Page ${pageNum} of ${total}`, PAGE_WIDTH - RIGHT_MARGIN, footerY + 2, { align: 'right' });
      
      // Confirmation number on left
      doc.text(confirmationNumber, LEFT_MARGIN, footerY + 2);
    };

    // --- Generate PDF content in proper order ---
    drawHeroHeader();
    drawContactBar();
    drawBookingDetails();
    drawGuestInfo();
    drawPricingInfo();
    drawHotelPolicies();
    drawPaymentMethods();
    drawAmenities();

    // Add footer to all pages
    const totalPages = doc.internal.getNumberOfPages();
    for (let p = 1; p <= totalPages; p++) {
      drawFooterOnPage(p, totalPages);
    }

    // Save PDF
    const fileName = `HotelVoucher_${confirmationNumber}_${new Date().toISOString().slice(0, 10)}.pdf`;
    doc.save(fileName);

  } catch (err) {
    console.error('PDF generation error', err);
    alert('Error generating PDF. Please check the console for details.');
  } finally {
    isLoading.value = false;
  }
};
</script>