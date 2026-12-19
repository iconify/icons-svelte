<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hgueu7d7h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hgueu7d7h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:share-2-broken" {...props}></Icon>
