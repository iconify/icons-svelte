<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ptotpp-up.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ptotpp-up"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:diagram-sankey" {...props}></Icon>
