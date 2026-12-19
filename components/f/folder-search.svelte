<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrt1nyb1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrt1nyb1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-search" {...props}></Icon>
