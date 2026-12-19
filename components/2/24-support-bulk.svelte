<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d6y8hmb8k.css';
import '../../css/p/p5b_t4lru.css';
import '../../css/o/ogkk52a5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d6y8hmb8k"/><path class="p5b_t4lru"/><path class="ogkk52a5r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:24-support-bulk" {...props}></Icon>
