<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dvn4n1wbu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dvn4n1wbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-y" {...props}></Icon>
