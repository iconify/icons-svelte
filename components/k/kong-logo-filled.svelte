<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h2m3eccnb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h2m3eccnb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kong-logo-filled" {...props}></Icon>
