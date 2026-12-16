<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/feawvoh-l.css';
import '../../css/j/je-w6gsgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="feawvoh-l wm-a"/><path class="je-w6gsgh wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:pilcrow" {...props}></Icon>
