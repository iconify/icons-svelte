<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l70ce2z6j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l70ce2z6j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-3" {...props}></Icon>
