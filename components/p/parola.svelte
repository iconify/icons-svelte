<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/saxjk4b3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":108.44,"height":193.85};
const content = `<path class="saxjk4b3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:parola" {...props}></Icon>
