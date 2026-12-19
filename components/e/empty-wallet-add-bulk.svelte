<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yhl32zgde.css';
import '../../css/m/mig49p1hm.css';
import '../../css/a/axqc3wnkh.css';
import '../../css/v/vag5802ye.css';
import '../../css/j/jxab_cbvf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yhl32zgde"/><path class="mig49p1hm"/><path class="axqc3wnkh"/><path class="vag5802ye"/><path class="jxab_cbvf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:empty-wallet-add-bulk" {...props}></Icon>
