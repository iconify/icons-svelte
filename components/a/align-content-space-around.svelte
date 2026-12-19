<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ue8x_h3mz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ue8x_h3mz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-content-space-around" {...props}></Icon>
