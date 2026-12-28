<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g_g1b11rx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g_g1b11rx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:beaker" {...props}></Icon>
