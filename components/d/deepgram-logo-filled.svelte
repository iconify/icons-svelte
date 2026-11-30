<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/djthj0bgl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="djthj0bgl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deepgram-logo-filled" {...props}></Icon>
