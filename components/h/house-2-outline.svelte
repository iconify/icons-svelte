<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cvxyg5bxb.css';
import '../../css/e/e19b9jwpa.css';
import '../../css/g/gyck-d8xq.css';
import '../../css/w/wv71sqxpu.css';
import '../../css/m/m56ozq12f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cvxyg5bxb"/><path class="e19b9jwpa"/><path class="gyck-d8xq"/><path class="wv71sqxpu"/><path class="m56ozq12f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:house-2-outline" {...props}></Icon>
