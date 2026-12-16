<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oce7a78sg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oce7a78sg wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-metal-gloss" {...props}></Icon>
