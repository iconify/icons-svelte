<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eok4ppbsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eok4ppbsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bezier-bold" {...props}></Icon>
