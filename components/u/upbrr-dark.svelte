<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fo75vrbei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="fo75vrbei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:upbrr-dark" {...props}></Icon>
