<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f7mh5_v0k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f7mh5_v0k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:hard-hat" {...props}></Icon>
