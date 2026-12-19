<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gs3dlrbxe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gs3dlrbxe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-bold" {...props}></Icon>
