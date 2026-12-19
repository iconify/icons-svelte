<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c3awivb0e.css';
import '../../css/f/fv6n9xrqw.css';
import '../../css/k/k6vkg5dsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c3awivb0e"/><path class="fv6n9xrqw"/><path class="k6vkg5dsh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-tag-outline" {...props}></Icon>
