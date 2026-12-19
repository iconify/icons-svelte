<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zb3bcr1qu.css';
import '../../css/v/vqhyqkgww.css';
import '../../css/z/zqgt4kbfv.css';
import '../../css/s/sbfobi48w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="zb3bcr1qu"/><path class="vqhyqkgww"/><path class="zqgt4kbfv"/><path class="sbfobi48w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airdrop-outline" {...props}></Icon>
