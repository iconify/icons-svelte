<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xjfy4mbxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xjfy4mbxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:drawbar-trailer-solid" {...props}></Icon>
