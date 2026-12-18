<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jj19jebct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jj19jebct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:blob" {...props}></Icon>
