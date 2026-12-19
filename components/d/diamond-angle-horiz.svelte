<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qju2h7b5l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qju2h7b5l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diamond-angle-horiz" {...props}></Icon>
