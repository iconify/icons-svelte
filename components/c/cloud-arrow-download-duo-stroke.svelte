<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f5rbwyl9e.css';
import '../../css/u/ubz-5z5nl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f5rbwyl9e"/><path class="ubz-5z5nl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:cloud-arrow-download-duo-stroke" {...props}></Icon>
