<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hnx-um_7s.css';
import '../../css/z/z1nyakr2i.css';
import '../../css/v/v-dzpkwlt.css';
import '../../css/a/a8h6k6eyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hnx-um_7s"/><path class="z1nyakr2i"/><path class="v-dzpkwlt wm-a"/><path class="a8h6k6eyz wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:package-search" {...props}></Icon>
