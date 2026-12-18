<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i0al-jkdk.css';
import '../../css/d/dwfno0btt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i0al-jkdk"/><path class="dwfno0btt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:airplane-duo-stroke" {...props}></Icon>
