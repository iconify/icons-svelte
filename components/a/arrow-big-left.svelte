<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lbmolsb_q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lbmolsb_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-big-left" {...props}></Icon>
