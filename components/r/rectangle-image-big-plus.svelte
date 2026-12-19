<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_r0g-x8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_r0g-x8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-big-plus" {...props}></Icon>
