<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tda30lvxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tda30lvxf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-key" {...props}></Icon>
