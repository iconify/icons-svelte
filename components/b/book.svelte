<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wfg_i1bbc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wfg_i1bbc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:book" {...props}></Icon>
