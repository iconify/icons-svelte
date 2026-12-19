<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/k/k6vkg5dsh.css';
import '../../css/a/asrgn2fxs.css';
import '../../css/s/sact8nbpg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="k6vkg5dsh"/><path class="asrgn2fxs"/><path class="sact8nbpg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:24-support-outline" {...props}></Icon>
