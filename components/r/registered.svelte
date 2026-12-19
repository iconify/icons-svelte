<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wwut49b-s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wwut49b-s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:registered" {...props}></Icon>
