<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5-mnac2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n5-mnac2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:gitbook-logo-filled" {...props}></Icon>
