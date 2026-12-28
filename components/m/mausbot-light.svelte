<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pvhqo6bme.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pvhqo6bme"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mausbot-light" {...props}></Icon>
