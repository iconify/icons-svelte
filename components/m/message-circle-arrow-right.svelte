<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r5r_ctbdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r5r_ctbdr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-arrow-right" {...props}></Icon>
