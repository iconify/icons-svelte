<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oq8k_jc0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oq8k_jc0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:drop-shadow-up-right" {...props}></Icon>
