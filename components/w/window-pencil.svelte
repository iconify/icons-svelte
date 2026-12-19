<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tunc4tcyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tunc4tcyr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-pencil" {...props}></Icon>
