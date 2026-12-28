<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dgjfx6mcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dgjfx6mcs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:screw" {...props}></Icon>
