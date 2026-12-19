<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gj4kybb1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gj4kybb1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-sparkles" {...props}></Icon>
