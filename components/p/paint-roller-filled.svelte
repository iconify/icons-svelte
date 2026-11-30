<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/khta1cbcy.css';
import '../../css/t/tt19l1bbw.css';
import '../../css/w/w65o0-bei.css';
import '../../css/u/u4c6psz-v.css';
import '../../css/o/ob790gbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="khta1cbcy"/><path class="tt19l1bbw"/><path class="w65o0-bei"/><path class="u4c6psz-v"/><path class="ob790gbsh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:paint-roller-filled" {...props}></Icon>
