<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aq8olqv4j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aq8olqv4j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:emoji-square-sweat" {...props}></Icon>
