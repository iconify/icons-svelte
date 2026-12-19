<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xb0ojab6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xb0ojab6b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forbidden-2-bold" {...props}></Icon>
