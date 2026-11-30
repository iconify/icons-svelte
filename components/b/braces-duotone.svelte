<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/wj7fc-bap.css';
import '../../css/z/zxjtai3qa.css';
import '../../css/b/bapextbar.css';
import '../../css/l/l-52ecb-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wj7fc-bap"/><path class="zxjtai3qa"/><path class="bapextbar"/><path class="l-52ecb-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:braces-duotone" {...props}></Icon>
