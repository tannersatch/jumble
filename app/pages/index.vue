<template>
  <div>
    <UPageHero
      title="Jumble"
      description="The ultimate song selection tool for Surge Fit and Barre instructors. Effortlessly create fresh and engaging playlists for your classes."
      :links="[{
        label: 'Get Started',
        trailingIcon: 'i-lucide-arrow-right',
        size: 'xl'
      }]"
    />

    <UPageSection
      id="features"
      title="Your Class, Your Vibe, Simplified"
      description="Jumble is designed to take the guesswork out of your class preparation. Spend less time searching for music and more time perfecting your routines."
      :features="[{
        icon: 'i-lucide-shuffle',
        title: 'Random Song Selection',
        description: 'Instantly generate a list of songs perfectly suited for your Surge or Barre class. Our smart algorithm ensures a great mix every time.'
      }, {
        icon: 'i-lucide-database',
        title: 'Connect with Surge & Barre',
        description: 'Sync with the official Surge and Barre databases to see which songs already have workout choreography. Plan your classes with confidence.'
      }, {
        icon: 'i-lucide-music',
        title: 'Create & Export Playlists',
        description: 'Link your Spotify or Apple Music account to create and save playlists directly from Jumble. Your class-ready playlist is just a click away.'
      }]"
    />
  </div>
</template>
