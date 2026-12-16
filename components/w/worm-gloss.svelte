<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z3bn3yf1z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k z3bn3yf1z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:worm-gloss" {...props}></Icon>
