<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kj-o5fbmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kj-o5fbmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:leather-off" {...props}></Icon>
