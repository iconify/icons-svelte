<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hoadj3nds.css';
import '../../css/q/qb34-1bxa.css';
import '../../css/s/smtd92ddr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hoadj3nds"/><path class="qb34-1bxa"/><path class="smtd92ddr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:eos-eos-bulk" {...props}></Icon>
