<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lrun2fb7z.css';
import '../../css/e/el0adrk2r.css';
import '../../css/p/pzd7bbsli.css';
import '../../css/x/xzathbbic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lrun2fb7z"/><path class="el0adrk2r"/><path class="pzd7bbsli"/><path class="xzathbbic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:search-duotone" {...props}></Icon>
