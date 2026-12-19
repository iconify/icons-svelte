<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hw3np4btt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hw3np4btt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:apple" {...props}></Icon>
