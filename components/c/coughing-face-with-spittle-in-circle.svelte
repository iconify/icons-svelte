<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m7od_cb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="m7od_cb6l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:coughing-face-with-spittle-in-circle" {...props}></Icon>
