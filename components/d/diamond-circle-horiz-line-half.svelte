<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vbrkd4bey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vbrkd4bey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-circle-horiz-line-half" {...props}></Icon>
