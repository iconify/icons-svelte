<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j4-dizb7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j4-dizb7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-center-vert-simple" {...props}></Icon>
