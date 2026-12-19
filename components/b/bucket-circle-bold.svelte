<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w-26bczzi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w-26bczzi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bucket-circle-bold" {...props}></Icon>
