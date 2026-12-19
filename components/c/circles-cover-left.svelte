<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/twlowbejn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="twlowbejn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circles-cover-left" {...props}></Icon>
