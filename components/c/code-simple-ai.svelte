<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ii85doqdf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ii85doqdf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:code-simple-ai" {...props}></Icon>
