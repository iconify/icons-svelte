<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kvjo8ebwp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kvjo8ebwp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bezier-quick" {...props}></Icon>
