<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bhayq-20h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bhayq-20h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:vidicon-audio" {...props}></Icon>
