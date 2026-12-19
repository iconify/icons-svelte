<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hfo3efbmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hfo3efbmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:orchestrator" {...props}></Icon>
