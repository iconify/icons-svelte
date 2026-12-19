<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/si0sv6krz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="si0sv6krz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:server-3" {...props}></Icon>
