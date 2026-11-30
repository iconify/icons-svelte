<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7ai4lb5t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j7ai4lb5t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:authelia-logo" {...props}></Icon>
