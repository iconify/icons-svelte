<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x2p7v4bet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x2p7v4bet"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:json-web-tokens-logo-filled" {...props}></Icon>
