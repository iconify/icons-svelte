<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oosn26obc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oosn26obc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:circle-person-arms-spread" {...props}></Icon>
