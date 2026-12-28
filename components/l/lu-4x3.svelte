<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lyroak62h.css';
import '../../css/d/dwdj3_b_r.css';
import '../../css/z/z8ps-b1jm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="lyroak62h"/><path class="dwdj3_b_r"/><path class="z8ps-b1jm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:lu-4x3" {...props}></Icon>
