<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mnto-1b1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mnto-1b1m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flask-round-gloss" {...props}></Icon>
