<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n8r__2bxs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n8r__2bxs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:clapperboard-text" {...props}></Icon>
