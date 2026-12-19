<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kl0_6nbsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kl0_6nbsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-tall-music" {...props}></Icon>
