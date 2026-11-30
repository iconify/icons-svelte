<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f6_7g4rdz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f6_7g4rdz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:umbraco-logo-filled" {...props}></Icon>
