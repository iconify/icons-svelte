<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n--2jx0ic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n--2jx0ic"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-smirk" {...props}></Icon>
