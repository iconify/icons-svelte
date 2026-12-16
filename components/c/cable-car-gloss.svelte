<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_9hn1h9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k y_9hn1h9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:cable-car-gloss" {...props}></Icon>
