<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c7ci2z9dg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c7ci2z9dg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:revealjs-logo-filled" {...props}></Icon>
