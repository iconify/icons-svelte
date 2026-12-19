<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gz0mm751c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gz0mm751c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:disc-3" {...props}></Icon>
