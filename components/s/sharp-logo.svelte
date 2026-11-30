<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t_-ozlfet.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t_-ozlfet"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sharp-logo" {...props}></Icon>
