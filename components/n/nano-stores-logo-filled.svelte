<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfb37-byb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pfb37-byb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nano-stores-logo-filled" {...props}></Icon>
