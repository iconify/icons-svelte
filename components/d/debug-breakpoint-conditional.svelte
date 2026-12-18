<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj-5chk8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path clip-rule="evenodd" class="lj-5chk8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="codicon:debug-breakpoint-conditional" {...props}></Icon>
