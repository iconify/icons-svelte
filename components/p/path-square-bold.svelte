<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mfk1tj91g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mfk1tj91g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:path-square-bold" {...props}></Icon>
