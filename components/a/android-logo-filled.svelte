<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ise4et1en.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ise4et1en"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:android-logo-filled" {...props}></Icon>
