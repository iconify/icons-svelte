<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx35tdw5g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sx35tdw5g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-naughty" {...props}></Icon>
