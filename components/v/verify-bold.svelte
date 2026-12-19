<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a1wyc6b1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a1wyc6b1v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:verify-bold" {...props}></Icon>
