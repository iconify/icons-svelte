<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f4vfano8a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="f4vfano8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon-plain:googleforms" {...props}></Icon>
