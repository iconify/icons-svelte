<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isl0nkb3d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isl0nkb3d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-down" {...props}></Icon>
