<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sfy472g9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sfy472g9v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:firebase-logo" {...props}></Icon>
