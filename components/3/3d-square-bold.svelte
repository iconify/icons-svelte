<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v21xer3gk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v21xer3gk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3d-square-bold" {...props}></Icon>
