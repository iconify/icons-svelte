<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cju5a2b5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cju5a2b5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:json-web-tokens-logo" {...props}></Icon>
