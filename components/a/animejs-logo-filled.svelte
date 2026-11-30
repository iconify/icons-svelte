<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uq6oo6k_t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uq6oo6k_t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:animejs-logo-filled" {...props}></Icon>
