<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dpva0_m4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dpva0_m4q wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shrimp-gloss" {...props}></Icon>
