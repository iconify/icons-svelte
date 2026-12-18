<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hnu0dybzp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hnu0dybzp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:google" {...props}></Icon>
