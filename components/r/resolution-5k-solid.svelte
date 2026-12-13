<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vg5hwyb5s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vg5hwyb5s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:resolution-5k-solid" {...props}></Icon>
