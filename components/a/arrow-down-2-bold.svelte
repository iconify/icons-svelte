<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_cryvbdc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y_cryvbdc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-down-2-bold" {...props}></Icon>
