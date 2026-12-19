<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5mnn-bbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y5mnn-bbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-forward-slash" {...props}></Icon>
