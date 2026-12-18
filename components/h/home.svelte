<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m3x22ph3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m3x22ph3h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:home" {...props}></Icon>
