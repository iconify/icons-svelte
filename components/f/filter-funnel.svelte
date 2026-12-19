<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jfmv2da6x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jfmv2da6x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:filter-funnel" {...props}></Icon>
