<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q4ykrqmje.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q4ykrqmje"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drop-shadow-right" {...props}></Icon>
