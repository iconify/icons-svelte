<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s8ibc4hna.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s8ibc4hna"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-line-left" {...props}></Icon>
