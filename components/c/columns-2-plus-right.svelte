<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w0kf-vbmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w0kf-vbmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:columns-2-plus-right" {...props}></Icon>
