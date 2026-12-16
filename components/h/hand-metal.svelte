<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/ttp9w1b0r.css';
import '../../css/f/fc5h4wbrq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ttp9w1b0r wm-k"/><path class="fc5h4wbrq wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:hand-metal" {...props}></Icon>
