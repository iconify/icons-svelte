<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hto30ybvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hto30ybvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:train-high-speed" {...props}></Icon>
