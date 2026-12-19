<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pq025ebct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pq025ebct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:border-radius-bottom-right" {...props}></Icon>
