<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tgwo-fbmi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tgwo-fbmi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:building-glass-2" {...props}></Icon>
