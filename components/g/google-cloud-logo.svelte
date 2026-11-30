<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u7qyxtbmw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u7qyxtbmw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-cloud-logo" {...props}></Icon>
