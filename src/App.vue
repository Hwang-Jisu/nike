<template>
  <div id="app">
    <figure class="vid">
      <video autoplay muted loop>
        <source src="@/assets/img/nike.mp4" type="video/mp4" />
      </video>
    </figure>
    
    <h1><a href="#"><img src="@/assets/img/logo2.png" alt="logo"></a></h1>
    
    <header>
      <ul id="gnb">
        <li
        v-for="(menu, i) in gnbMenu"
        :key="i"
        :class="{ on: currentMenu === i }"
        @mouseover = 'currentMenu = i'
        >
          <a href="#">
            <em><i :class="menu.icon"></i>{{ menu.title }}</em>
          </a>
          <ul
          v-if="menu.sub && menu.sub.length">
            <li v-for="(sub, j) in menu.sub" :key="j">
              <a href="#">{{ sub }}</a>
            </li>
          </ul>
        </li>
      </ul>
    </header>

  <ul id="sns">
    <li v-for="sns in snsIcons" :key="sns.icon">
      <a href="#"><i :class="sns.icon"></i></a>
    </li>
  </ul>

  <section class="txtBox">
    <p class="txt">Best Qualified<b>AIR MAX</b></p>
    <p class="tit">50<em>/24</em></p>
  </section>

  <section id="side">
    <div class="con">
      <p
      v-for="(item, i) in sideContents"
      :key="i"
      :style="{ bottom: item.bottom }"
      >
      <em>{{ item.title }}</em>
      <a href="#"><img :src="item.img" alt="" /></a>
    </p>
  </div>
  <div class="btnContents">
    <i v-for="n in 3" :key="n" class="fa-solid fa-angles-left"></i>
  </div>
  </section>
</div>
</template>

<script setup>
import { ref } from 'vue';

  const currentMenu = ref(0)

  const gnbMenu = [
    {
      title: 'About NIKE',
      icon: 'fa-solid fa-arrows-rotate fa-spin',
      sub: ['English']
    },
    {
      title: 'Brand Info',
      sub: ['SUB', 'SUB', 'SUB', 'SUB']
    },
    {
      title: 'Community',
      sub: ['SUB', 'SUB', 'SUB']
    },
    {
      title: 'Product Value',
      sub: ['SUB', 'SUB']
    },
    {
      title: 'Company History',
      sub: ['SUB']
    }
  ]

  const snsIcons = [
    {icon: 'fa-brands fa-facebook'},
    {icon: 'fa-brands fa-instagram'},
    {icon: 'fa-brands fa-youtube'},
    {icon: 'fa-brands fa-x-twitter'},
    {icon: 'fa-brands fa-android'}
  ]

  const sideContents = [
    {
      title: 'Event & Community',
      img: new URL('@/assets/img/pic1.png', import.meta.url).href,
      bottom: '270px'
    },
    {
      title: 'News & Notice',
      img: new URL('@/assets/img/pic2.png', import.meta.url).href,
      bottom: '160px'
    },
    {
      title: 'Product & Review',
      img: new URL('@/assets/img/pic3.png', import.meta.url).href,
      bottom: '50px'
    },
  ]
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Play:wght@400;700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Monoton&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
li {
  list-style: none;
}
a {
  text-decoration: none;
  color: inherit;
}

body {
  position: fixed;
  width: 100%;
  height: 100%;
  background: #111;
}

.vid {
  position: fixed;
  left: 0;
  top: 0;
  width: 100%;
  height: 100%;
  opacity: 0.9;

  video {
    width: 100%;
    min-width: 1600px;
  }
}

h1 {
  position: fixed;
  left: 40px;
  top: 40px;
  z-index: 10;

  a {
    display: block;

    img {
      width: 280px;
    }
  }
}

header {
  position: fixed;
  top: 0;
  left: -420px;
  width: 700px;
  height: 100%;
  background: linear-gradient(-45deg, #e6fc55, #b9fb05, #97e031);
  transform: skewX(-40deg);
}

#gnb {
  position: absolute;
  right: 0;
  top: 150px;
  width: 220px;

  > li {
    position: relative;

    > a {
      display: block;
      width: 220px;
      height: 50px;
      margin-bottom: 3px;
      padding-right: 40px;
      font: bold 18px/3 'Play', sans-serif;
      color: #222;
      text-align: right;

      em {
        display: inline-block;
        transform: skewX(40deg);

        i {
          margin-right: 20px;
        }
      }
    }

    &.on > a,
    &:hover > a {
      background: #111;
      color: #fff;
    }

    > ul {
      position: absolute;
      top: 0;
      left: 0;
      opacity: 0;
      transition: 0.5s;

      li a {
        display: block;
        width: 150px;
        height: 40px;
        margin-bottom: 3px;
        padding-left: 50px;
        border-bottom: 1px solid #b9fb05;
        background: #222;
        color: #fff;
        font: bold 16px/2.5 arial;
        transition: 0.5s;

        &:hover {
          background: #b9fb05;
          color: #333;
        }
      }
    }

    &:hover > ul,
    &.on ul {
      left: 205px;
      opacity: 0.8;
    }

    &.on ul a {
      background: #333;
      opacity: 0.7;
    }
  }
}

#sns {
  position: fixed;
  top: 60px;
  right: 50px;

  li {
    float: left;
    margin-right: 30px;

    .fa-brands {
      font-size: 25px;
      color: #b9fb05;
      opacity: 0.5;
      transition: 0.5s;

      &:hover {
        opacity: 1;
        transform: scale(1.4);
      }
    }
  }
}

.txtBox {
  position: fixed;
  top: 200px;
  right: 70px;
  width: 340px;
  height: 280px;

  .txt {
    position: absolute;
    top: 200px;
    right: 0;
    font-size: 34px;
    font-family: 'Play', sans-serif;
    color: #bbb;
    letter-spacing: -2px;

    b {
      margin-left: 20px;
      font: bold 34px arial;
      color: #b9fb05;
    }
  }

  .tit {
    position: absolute;
    top: 0;
    right: 0;
    font-size: 160px;
    font-family: 'Monoton', sans-serif;
    color: #b9fb05;

    em {
      font-size: 50px;
      font-family: 'Play', sans-serif;
      color: #fff;
    }
  }
}

#side {
  position: fixed;
  bottom: 0;
  right: -800px;
  width: 800px;
  height: 100%;
  background: #111;
  opacity: .5;
  transform: skewX(-40deg);
  transition: .5s;
  &:hover {
    right: -500px;
    opacity: .8;
    .con {
      left: 50px;
    }
    .btnContents {
      left: 700px;
    }
  }
  .con {
    position: absolute;
    bottom: 0;
    left: 150px;
    width: 400px;
    height: 100%;
    padding: 10px;
    background: #000;
    transition: 1s;
    p {
      position: absolute;
      width: 300px;
      height: 100px;
      transform: translateX(200px);
      transition: all .6s ease;

      em {
        display: inline-block;
        transform: skewX(40deg);
        font: bold 16px/1.7 arial;
        color: #a0bd50;
      }
      img {
        width: 300px;
        height: 70px;
        opacity: .3;
        transition: .5s;
        &:hover {
          opacity: 1;
        }
      }
    }
    &:hover p {
      transform: translateX(0px);
    }
  }
  .btnContents {
    position: absolute;
    bottom: 40px;
    left: 100px;
    width: 150px;
    height: 50px;
    color: #b9fb05;
    transform: skewX(40deg);
    i {
      position: absolute;
      bottom: 0;
      right: 0;
      font-size: 60px;
      &:nth-child(1) {
        animation: ani 1.5s linear infinite 0s;
      }
      &:nth-child(2) {
        animation: ani 1.5s linear infinite 0.5s;
      }
      &:nth-child(3) {
        animation: ani 1.5s linear infinite 1s;
      }
    }
  }
}

@keyframes ani {
  0% {
    right: 0;
    opacity: 1;
  }
  100% {
    right: 100px;
    opacity: 0;
  }
}
</style>
