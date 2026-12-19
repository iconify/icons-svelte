<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wkrns0b8c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wkrns0b8c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-happy" {...props}></Icon>
