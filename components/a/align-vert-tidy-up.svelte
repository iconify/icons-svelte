<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ax3o4_bgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ax3o4_bgs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-vert-tidy-up" {...props}></Icon>
