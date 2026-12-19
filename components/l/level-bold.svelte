<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w50pz7zxh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w50pz7zxh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:level-bold" {...props}></Icon>
