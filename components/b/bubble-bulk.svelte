<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tm5699bmv.css';
import '../../css/s/s1td0uv4t.css';
import '../../css/p/p21jvkcxd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tm5699bmv"/><path class="s1td0uv4t"/><path class="p21jvkcxd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bubble-bulk" {...props}></Icon>
