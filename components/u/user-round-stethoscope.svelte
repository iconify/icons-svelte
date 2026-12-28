<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ev0s8q7ew.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ev0s8q7ew"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-stethoscope" {...props}></Icon>
