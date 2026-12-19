<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yc4oefbxk.css';
import '../../css/p/pa2m4-noz.css';
import '../../css/g/gkenfsb2v.css';
import '../../css/q/qd_wuxbbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yc4oefbxk"/><path class="pa2m4-noz"/><path class="gkenfsb2v"/><path class="qd_wuxbbd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airdrop-bold" {...props}></Icon>
