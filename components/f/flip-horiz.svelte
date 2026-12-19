<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qcrsp0bxc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qcrsp0bxc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:flip-horiz" {...props}></Icon>
