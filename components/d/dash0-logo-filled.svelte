<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/may0skhur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="may0skhur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:dash0-logo-filled" {...props}></Icon>
