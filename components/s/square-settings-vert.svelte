<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xsgxk4fwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xsgxk4fwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-settings-vert" {...props}></Icon>
