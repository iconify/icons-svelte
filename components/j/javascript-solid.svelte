<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mzxenwbyh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mzxenwbyh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:javascript-solid" {...props}></Icon>
