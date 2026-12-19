<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/ns9ck4loj.css';
import '../../css/u/u5d0xccog.css';
import '../../css/o/obpwq5b_z.css';
import '../../css/u/u84w02k9f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ns9ck4loj"/><path class="u5d0xccog"/><path class="obpwq5b_z"/><path class="u84w02k9f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:binance-usd-busd-bold" {...props}></Icon>
