<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qr_-pr26i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qr_-pr26i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:clapperboard-off-solid" {...props}></Icon>
