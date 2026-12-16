<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kxjyci0gy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kxjyci0gy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:lamp-floor-gloss" {...props}></Icon>
