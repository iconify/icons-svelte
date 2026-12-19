<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/igo1ubbkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="igo1ubbkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:mastodon-wordmark" {...props}></Icon>
