<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ecaxembxp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ecaxembxp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deepmind-logo-filled" {...props}></Icon>
