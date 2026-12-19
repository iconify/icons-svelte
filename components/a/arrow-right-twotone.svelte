<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g0tybsb3t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g0tybsb3t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-twotone" {...props}></Icon>
