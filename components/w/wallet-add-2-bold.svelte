<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cwxvntbmd.css';
import '../../css/c/ckgyrccsq.css';
import '../../css/i/i0xgdnbxb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cwxvntbmd"/><path class="ckgyrccsq"/><path class="i0xgdnbxb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wallet-add-2-bold" {...props}></Icon>
