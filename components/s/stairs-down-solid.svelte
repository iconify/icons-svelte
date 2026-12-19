<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwe3v3bvy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fwe3v3bvy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:stairs-down-solid" {...props}></Icon>
