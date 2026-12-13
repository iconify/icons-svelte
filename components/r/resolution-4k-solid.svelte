<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l3d97pbea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l3d97pbea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:resolution-4k-solid" {...props}></Icon>
