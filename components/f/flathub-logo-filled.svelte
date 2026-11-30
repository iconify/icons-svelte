<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awifbebjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="awifbebjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flathub-logo-filled" {...props}></Icon>
