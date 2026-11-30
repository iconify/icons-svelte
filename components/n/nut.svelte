<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lzyk5cbht.css';
import '../../css/t/tgbtofu1g.css';
import '../../css/k/kg90764oa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lzyk5cbht"/><path class="tgbtofu1g"/><path class="kg90764oa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nut" {...props}></Icon>
