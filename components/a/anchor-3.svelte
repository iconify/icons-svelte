<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rqah3elea.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rqah3elea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:anchor-3" {...props}></Icon>
