<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wk9b92bcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wk9b92bcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:badge-plus" {...props}></Icon>
