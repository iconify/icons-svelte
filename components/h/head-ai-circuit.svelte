<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hz2szvgua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hz2szvgua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:head-ai-circuit" {...props}></Icon>
