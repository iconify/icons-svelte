<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m518f8g-c.css';
import '../../css/s/s2ym6w18u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="m518f8g-c"/><path class="s2ym6w18u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:1337x" {...props}></Icon>
