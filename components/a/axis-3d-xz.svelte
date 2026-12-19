<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nl4y16bth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nl4y16bth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:axis-3d-xz" {...props}></Icon>
