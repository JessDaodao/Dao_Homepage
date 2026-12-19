<template>
  <div>
    <PageHeader title="友情链接" />

    <div class="links-list">
      <ClickTilt v-for="link in links" :key="link.name">
        <GlowBorder>
          <a
            :href="link.url"
            class="link-item"
            target="_blank"
            rel="noopener noreferrer"
          >
            <ImgLazy class="link-avatar" :src="link.avatar" alt="" />
            <div class="link-text">
              <span class="link-name">{{ link.name }}</span>
              <span class="link-desc">{{ link.desc }}</span>
            </div>
          </a>
        </GlowBorder>
      </ClickTilt>
    </div>
    <p class="links-hint">交换友链请联系 <a class="hint-email" href="mailto:694428809@qq.com">694428809@qq.com</a></p>
  </div>
</template>

<script setup>
useHead({ title: '友情链接' })

const links = [
  { name: '千景', desc: '设计巨神', url: 'https://raku404.com/', avatar: 'https://q2.qlogo.cn/headimg_dl?dst_uin=1664147500&spec=100&v=0.26750974337065003' },
  { name: '落雨', desc: '皮肤站大手子', url: 'https://moeluoyu.xyz/', avatar: 'https://q2.qlogo.cn/headimg_dl?dst_uin=1498640871&spec=100&v=0.26750974337065003' },
  { name: '薄荷树莓', desc: '运维大手子', url: 'https://mintraspberry.cool/', avatar: 'https://q2.qlogo.cn/headimg_dl?dst_uin=1196235337&spec=100&v=0.26750974337065003' },
  { name: '彬彬', desc: '在代码与方块之间', url: 'https://zxabinbina.cc.cd/', avatar: 'https://q2.qlogo.cn/headimg_dl?dst_uin=447933979&spec=100&v=0.26750974337065003' },
]
</script>

<style scoped>
.links-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.link-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 12px;
  padding: 8px 10px;
  border-radius: 12px;
  background-color: #fdf5e6;
  text-decoration: none;
  transition: background-color 0.2s;
}

.link-item:hover {
  background-color: #f7e8c6;
}

.link-avatar {
  width: 40px;
  height: 40px;
  border-radius: 8px;
  flex-shrink: 0;
}

.link-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.link-name {
  font-size: 15px;
  font-weight: 600;
  color: #7a6520;
}

.link-desc {
  font-size: 13px;
  color: #a09060;
}

.links-hint {
  margin: 14px 0 0;
  font-size: 13px;
  color: #999;
  text-align: left;
}

.hint-email {
  color: #7a6520;
  text-decoration: none;
  transition: color 0.2s;
}

.hint-email:hover {
  color: #b8973a;
}
</style>
