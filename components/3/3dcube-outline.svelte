<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/m023dnbyw.css';
import '../../css/k/kof2cac4b.css';
import '../../css/u/uqcne-bnt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="m023dnbyw"/><path class="kof2cac4b"/><path class="uqcne-bnt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3dcube-outline" {...props}></Icon>
