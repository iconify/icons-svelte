<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cvkh0z8gq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cvkh0z8gq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:julia-logo-filled" {...props}></Icon>
