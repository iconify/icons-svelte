<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wwa6rvbsz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wwa6rvbsz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-axis-3d" {...props}></Icon>
