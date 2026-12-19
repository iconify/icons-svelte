<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ip6jzppgi.css';
import '../../css/z/zvw1vie2k.css';
import '../../css/o/o-7z-tbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ip6jzppgi"/><path class="zvw1vie2k"/><path class="o-7z-tbda"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tree-outline" {...props}></Icon>
