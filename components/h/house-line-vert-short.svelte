<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o_00k4yft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o_00k4yft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:house-line-vert-short" {...props}></Icon>
