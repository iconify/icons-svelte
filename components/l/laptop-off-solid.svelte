<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gccowk57n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gccowk57n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:laptop-off-solid" {...props}></Icon>
