<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/irywgkbld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="irywgkbld"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:android-solid" {...props}></Icon>
