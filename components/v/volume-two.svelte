<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q7jb6o8aq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q7jb6o8aq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:volume-two" {...props}></Icon>
