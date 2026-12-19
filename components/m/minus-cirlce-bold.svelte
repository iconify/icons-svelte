<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ffrsswbfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ffrsswbfn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:minus-cirlce-bold" {...props}></Icon>
